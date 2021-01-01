# SCSI

The Windows Driver Kit (WDK) includes sample code (MS-PL licensed) for using SPTI (SCSI Pass Through Interface). HP's manual for my LTO drive is so long it is split into 5 volumes:

1. Hardware Integration
2. Software Integration Guide
3. Host Interface Guide
4. Specifications
5. UNIX, Linux and OpenVMS Configuration Guide

Volume 3 is 273 pages and details all of the SCSI CDB commands the HP 6250 drive understands, and building spti.exe from the WDK and running ```spti Tape0``` from an administrative command prompt returns information about my tape drive. Further, ```scsi.h``` included in ```spti.c``` has structs for ```_SECURITY_PROTOCOL_IN``` (SPIN) and ```_SECURITY_PROTOCOL_OUT``` (SPOUT) from SPC-4, which I assume is backwards-compatible with the SPC-3 standard supported by my drive. ```SPOUT``` is the command used to load an encryption key into an LTO drive.

The LTO organisation claims that hardware encryption is as simple as sending a 256-bit symmetric encryption key to a drive. It has been 21 years since I last connected a SCSI device to a computer, and I have never really directly communicated with hardware - my GPU dabbling has used APIs like DirectWrite and DirectX. To speak to the tape drive, I need to learn how to read SCSI CDB definitions and how to communicate using them.

The problem with SCSI is that it is old and that consumer devices standardised on IDE/PATA, SATA, and USB. That means there are much fewer tutorials, videos, and guides for SCSI/SAS than there are for SATA. That is compounded by the fact we're wanting to talk to the drive rather than use a tool to talk to the drive, so "how to" is going to give limited Google results.

## SPTI Sample

As a start, let's deconstruct spti.c. Its ```main(int argc, char *argv[])``` starts with some variable declarations, converts the path in ```argv[1]``` to ```\\.\Tape0``` (in the case of running ```spti.exe Tape0```), converts ```argv[2][0]``` to a read/write ```shareMode```, and then opens a ```HANDLE```:

```cpp
fileHandle = CreateFile(string,
    accessMode,
    shareMode,
    NULL,
    OPEN_EXISTING,
    0,
    NULL);
```

If the ```HANDLE``` is ```INVALID_HANDLE_VALUE``` an error is returned, otherwise it goes on to set ```status``` (a ```BOOL```):

```cpp
status = QueryPropertyForDevice(fileHandle, &alignmentMask, &srbType);
```

The ```QueryPropertyForDevice()``` function contains a loop that (a) gets the size needed for the adaptor descriptor, (b) allocates and retrieves the adaptor descriptor, (c) gets the size needed for the device descriptor, (d) allocates and retrieves the device descriptor. For all four a call is made to ```DeviceIoControl()```, and at the end ```FALSE``` is returned if there was a non-OK error.

After ```status``` is set, an error is returned if it isn't ```TRUE```. Otherwise, ```alignmentMask``` is printed as ```%08x``` and we reach the comment ```// Send SCSI Pass Through```.

The value of ```*srbType``` is used in some if/else blocks, with ```if (srbType == 1)``` and ```else```. It was set in loop (b), taking the value of ```adapterDescriptor->SrbType```, with the Win32 documentation for ```STORAGE_ADAPTER_DESCRIPTOR``` stating SrbType "Specifies the SCSI request block (SRB) type used by the HBA." ```SRB_TYPE_SCSI_REQUEST_BLOCK``` means "The HBA uses SCSI request blocks.", whereas ```SRB_TYPE_STORAGE_REQUEST_BLOCK``` means "The HBA uses extended SCSI request blocks."

```srb.h``` included by ```scsi.h``` sets the following:

```cpp
// Define SRB types supported
#define SRB_TYPE_SCSI_REQUEST_BLOCK         0
#define SRB_TYPE_STORAGE_REQUEST_BLOCK      1
```

The basic difference is that STORAGE_REQUEST_BLOCK is the newer (extended) SCSI_REQUEST_BLOCK. Extended SRBs (STORAGE_REQUEST_BLOCK) were designed to replace legacy SRBs (SCSI_REQUEST_BLOCK). As I am only considering Windows 10 (extended SRBs were introduced in Windows 8), I can probably reduce the ```else``` to an unsupported error.

An SRB is, essentially, a Win32 wrapper around a CDB. Windows uses SRBs, SCSI uses CDBs.

This is, therefore, an example of how to create a CDB using SPTI:

```cpp
puts("            ***** MODE SENSE -- return all pages *****");
puts("            *****      with SenseInfo buffer     *****\n");

if(srbType == 1)
{
    ZeroMemory(&sptwb_ex,sizeof(SCSI_PASS_THROUGH_WITH_BUFFERS_EX));
    sptwb_ex.spt.Version = 0;
    sptwb_ex.spt.Length = sizeof(SCSI_PASS_THROUGH_EX);
    sptwb_ex.spt.ScsiStatus = 0;
    sptwb_ex.spt.CdbLength = CDB6GENERIC_LENGTH;
    sptwb_ex.spt.StorAddressLength = sizeof(STOR_ADDR_BTL8);
    sptwb_ex.spt.SenseInfoLength = SPT_SENSE_LENGTH;
    sptwb_ex.spt.DataOutTransferLength = 0;
    sptwb_ex.spt.DataInTransferLength = 192;
    sptwb_ex.spt.DataDirection = SCSI_IOCTL_DATA_IN;
    sptwb_ex.spt.TimeOutValue = 2;
    sptwb_ex.spt.StorAddressOffset =
        offsetof(SCSI_PASS_THROUGH_WITH_BUFFERS_EX,StorAddress);
    sptwb_ex.StorAddress.Type = STOR_ADDRESS_TYPE_BTL8;
    sptwb_ex.StorAddress.Port = 0;
    sptwb_ex.StorAddress.AddressLength = STOR_ADDR_BTL8_ADDRESS_LENGTH;
    sptwb_ex.StorAddress.Path = 0;
    sptwb_ex.StorAddress.Target = 1;
    sptwb_ex.StorAddress.Lun = 0;
    sptwb_ex.spt.SenseInfoOffset =
        offsetof(SCSI_PASS_THROUGH_WITH_BUFFERS_EX,ucSenseBuf);
    sptwb_ex.spt.DataOutBufferOffset = 0;
    sptwb_ex.spt.DataInBufferOffset =
        offsetof(SCSI_PASS_THROUGH_WITH_BUFFERS_EX,ucDataBuf);
    sptwb_ex.spt.Cdb[0] = SCSIOP_MODE_SENSE;
    sptwb_ex.spt.Cdb[2] = MODE_SENSE_RETURN_ALL;
    sptwb_ex.spt.Cdb[4] = 192;
    length = offsetof(SCSI_PASS_THROUGH_WITH_BUFFERS_EX,ucDataBuf) +
        sptwb_ex.spt.DataInTransferLength;

    status = DeviceIoControl(fileHandle,
                                IOCTL_SCSI_PASS_THROUGH_EX,
                                &sptwb_ex,
                                sizeof(SCSI_PASS_THROUGH_WITH_BUFFERS_EX),
                                &sptwb_ex,
                                length,
                                &returned,
                                FALSE);

    PrintStatusResultsEx(status,returned,&sptwb_ex,length);
}
```

```SCSI_PASS_THROUGH_WITH_BUFFERS_EX sptwb_ex;``` was defined at the start of main, with ```spti.h``` defining the struct:

```cpp
typedef struct _SCSI_PASS_THROUGH_WITH_BUFFERS_EX {
    SCSI_PASS_THROUGH_EX spt;
    UCHAR             ucCdbBuf[SPT_CDB_LENGTH-1];       // cushion for spt.Cdb
    ULONG             Filler;      // realign buffers to double word boundary
    STOR_ADDR_BTL8    StorAddress;
    UCHAR             ucSenseBuf[SPT_SENSE_LENGTH];
    UCHAR             ucDataBuf[SPTWB_DATA_LENGTH];     // buffer for DataIn or DataOut
} SCSI_PASS_THROUGH_WITH_BUFFERS_EX, *PSCSI_PASS_THROUGH_WITH_BUFFERS_EX;
```

So, the CDB definitions from the drive documentation get stored in ```sptwb_ex.spt.Cdb```, with ```sptwb_ex.spt``` being that documented by Microsoft at [```SCSI_PASS_THROUGH_EX```](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddscsi/ns-ntddscsi-_scsi_pass_through_ex).

```Cdb``` is an unsigned character array of variable length: ```UCHAR Cdb[ANYSIZE_ARRAY];```, so ```sptwb_ex.spt.Cdb[0] = SCSIOP_MODE_SENSE;``` means setting the first byte to ```0x1A``` or ```1Ah```: ```#define SCSIOP_MODE_SENSE 0x1A```. ```Cdb[2]``` for 6-byte Operation Code ```1Ah``` contains two fields, with the first two (most significant) bits being for page control, with two zeroes indicating *Report Current Values*. The lower 6 bits are for the page code, with ```0``` being no pages, ```3Fh``` being for all mode pages, and anything else being for that page. Based on that, we can assume that ```MODE_SENSE_RETURN_ALL``` equals ```0x3F```&hellip; ```#define MODE_SENSE_RETURN_ALL 0x3f```.

```Cdb[4]``` for 6-byte Operation Code ```1Ah``` is for *Allocation Length*: *Specifies the number of bytes that the host has allocated for returned MODE SENSE data.* We have ```sptwb_ex.spt.DataInTransferLength = 192``` but I can't yet determine if that is just a magic number or if there is a reason 192 bytes have been chosen.

```PrintStatusResultsEx()``` is then called. If there is an error it is printed, and if there is a SCSI status (i.e. not 0h) then sense info is printed (if applicable). Otherwise, the SCSI status, length of response, DataOut buffer, and DataIn buffer are printed.

What I need to do now is work out how to translate a CDB into an SRB, and the process I need to go through to load/clear encryption keys onto my drive. According to some documentation, LTO-5 introduced a change to encryption with the concept of wrapped keys, however that doesn't appear to change the overall method of getting a symmetric key into a drive.