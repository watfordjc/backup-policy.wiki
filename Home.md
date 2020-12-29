# Data Data Data

My data is currently in a state of disarray because of multiple laptops dying and needing the data recovered, using a different computer until fixed/replaced, and then not merging everything when switching (back) to the repaired/replacement device.

When my most recent laptop motherboard failure occurred and I had to search through 88 terabytes of data looking for the 1 megabyte file containing the decryption key for the drives in the dead laptop, I knew something had to be done.

There are three things I ultimately need:
1. A single place some data should be and a way to check for corruption.
2. A second copy of that data (a backup) that is there if I need it.
3. A clearly defined way of archiving data that I'm no longer using to both offload it from main storage and know where it is when I want it again.

## Data Categorisation

In order to determine the best way to store, backup, and archive data, the data needs to be categorised.

To start with, I am merging all of my **Documents** git repositories into a single repository. This is a slow process, but once it is done I am going to digitise all of my remaining paperwork and commit it to the repository, freeing up desk space so that I can start diagnosing the fault on my laptop.

With my documents in a single version controlled repository I can then start deciding how best to reorganise the data (such as by splitting pictures out into a git submodule), how best to backup the data, and how best to archive the data.

Some data can already be categorised: multimedia.

### Multimedia Categorisation

My multimedia files are in various formats, but in general they are in one of the following categories:

1. A large individual file.
2. A folder containing several related files.
3. A folder containing many related files.

Let's use regular media types as an example for each type:

1. A Windows 10 DVD ISO, ```/mnt/Media1/ISOs/Windows 10 English x64/Win10_1703_EnglishInternational_x64.iso```.
2. An unzipped downloaded music album, ```/mnt/Media1/Audio-Downloaded-FLAC-HD/Boston Pops/A Boston Pops Christmas - Live from Symphony Hall```.
3. A folder containing some live streams, ```/mnt/g/1b - Recorded Streams/Subnautica 2020```.

At present, the first type would have both a ```.md5``` file with it for integrity checking and a ```.torrent``` file so that, were a "piece" of the file corrupt it would in theory be possible to grab that piece from the second copy.

The only thing the second type have are internal checksums (if any). The FLAC file format, for example, includes such checksums and ```.flac``` files can be integrity tested (e.g. with ```flac -t```).

The third type would also have a ```.torrent``` file created for the directory so that the individual files can be integrity checked and if need be a good copy of a file can be copy/pasted over a bad one.

### Multimedia Backup and Archiving

Here's the thing: multimedia files invariably need format-shifting (or transcoding) so when it comes to backups and archives I need to adjust my terminology.

An archive copy should be **the** copy. It is the source file, it is the video before it is uploaded to YouTube, it is the video before it is converted to DVD-Video.

A backup copy should be a second copy of something that is not archived. In data lingo, a backup copy is a **warm** copy of something that is **hot**, whereas an archive copy is **cold**. In general, the **warm** copy should be in the same format as the **hot** copy.

At the moment I don't do data archiving. For multimedia files, I have a **hot** copy (e.g. on Media1) and a **warm** copy (e.g. on Media1External). I have bought an LTO-6 tape drive, a SAS HBA, and some media, however, as I do plan on starting to archive things.

## Archive Media

LTO tape is not like a hard disk drive.

On a disk drive, an unrecoverable read error just means that bit/block/sector is indeterminate, those bits might be truncated to zeros, might be delivered as is, or the whole file might be called corrupt by the software reading it and unable to be opened.

On LTO tape, an unrecoverable read error means one thing: this file is corrupt so I'm not going to let you read it.

On a file system like NTFS, you can use something like ```chkdsk``` to partially recover corrupt files. How the files are corrupted and what chunks of it are garbage is not something you'll know. All you can do is copy them from the corrupted files folder (such as ```$RECYCLE.BIN/S-1-5-21.../``` or ```FOUND.000```) to a suitably named folder such as ```/mnt/Media1/MKVs for Corruption Checking```.

The files might be corrupt, but without a hash (e.g. ```.md5```) or something more granular (e.g. ```.torrent```) it is not possible to say there is corruption let alone fix it. The MKV example is a video format though, so much like a CD skipping or some Japanese text appearing in a text file, the corruption might be visible/audible.

### LTO Tape Design

Another issue with archiving to LTO tape is the L: Linear. It took me some time to work out how LTO actually works, and the Wikipedia article's explanation wasn't that helpful. Analogy time.

#### Tennis Court Analogy

All versions of LTO tape to date have 4 data **bands**. Let's call these bands **tennis courts** without the nets - we're not playing tennis.

The four tennis courts are side by side, but there is fencing between each court with a gate you can use to get into the next court. You can also get to a court through its gate on the path along the length of the tennis prison, but that is really inefficient. So, you can either switch tennis court by going through the connecting gates, or you can leave the tennis area completely and reenter it.

A tennis court is a certain width. The runner is a certain width. The out area and the markings are the data inside the servo bands on the edges of the data bands telling the runner exactly where they are.

Writing data is running up and down the length of the tennis court, gradually moving along the width. If the tennis court is LTO-6, there are 34 **wraps**. Standing "in" at the near right corner you are in the first wrap. If you rotate 180 degrees on your left foot, you are now standing in the second wrap. There is a bit of overlap between wraps, and the data in each wrap faces the opposite direction of the one(s) next to it.

After you've run up and down the court 34 times (an even number) you are at the near left edge. You need to get to the near right edge of the next court and it is going to take you a moment to walk through the gate and reposition yourself. You run up and down 34 times, arrive at the near left edge, and you have now covered half the capacity of LTO-6, or 0.5 full file passes.

OK, the fences between the courts have gone but the fence surrounding the courts is still there. One you're inside the tennis area, you can now move diagonally to get to a certain area of a certain court. Once there, you can move in the direction of the wrap you're standing in (read or write data). Once you've covered the bit of ground you're interested in you can move diagonally to another area and repeat the process. This is an optimisation, and reduces wear on your running shoes (and the court surface) as you don't need to run back and forth just to get to the area you want to start in.

This analogy doesn't quite work as you only move side to side with the tennis courts moving backwards and forwards underneath you. I could cover tracks by making you a caterpillar with 32 feet, but analogising the head assembly as a whole is simpler.

#### LTO Drive and Tape Lifespan

So, that's how the tape head moves to write and read data. Entering the tennis area is **loading**, and leaving it is **unloading**. Entering court 2, running to the middle back, covering half a wrap, and then leaving the court, is inefficient. You are adding unnecessary wear to your shoes, to the court surface, and you're also adding wear to your jacket's zip every time your take it off and put it back on.

LTO tapes and LTO drive heads wear away. Optimally, for every **load**, you would read or write at least one wrap. For an LTO-6 tape, that would be 18.4 (uncompressed) gigabytes. An LTO-8 tape has 52 wraps per band, so one wrap would be 57.7 (uncompressed) gigabytes. I opted for LTO-6 because of the price of second hand drives *and* calculating the amount of data I would likely be writing/reading in one session.

Brand new "green" tapes are more abrasive as they haven't been "smoothed" by a tape drive yet. I have seen a figure suggesting that writing to 20% of the capacity of a tape will be enough to smooth it. Alternatively there is a $5,000 or so device that can clean new tapes.

Using new tapes for archiving purposes (i.e. writing to new tapes until full and never reformatting them after they've been written to) will wear out drive heads much faster than using tapes for backups (i.e writing to new tapes until you've used the "last" tape and then wiping and using the "first" tape again).

In fact, there was a problem with LTO-5 tapes in that some tape cartridges were so abrasive they were killing drive heads really quickly. The affected tape manufacturers changed the formulation for LTO-5 tapes, and from what I can see it was not an issue that affected LTO-6 tapes when they came to market.

Given the current cost of refurbished HP 6250 drives, I decided after a fair amount of research that an HP LTO-6 drive with HP LTO-6 tape is probably going to be sufficient for my archiving purposes. Although BaFe (barium ferrite) tape should be smoother, MP (metal particle) tape should be OK for my rather low volume use (30-120 TB of archived data, 12-48 "green" tapes).

LTO-8 drives with 12 TB native tapes (or LTO-10 drives with ~36 TB native tapes) should have come down in price by the time I have 120 TB of archived data. Unless my data generation speed increases significantly, by the time I have 48 tapes holding 120 TB of data I can migrate the data to 4 new LTO-10 tapes, format the LTO-6 tapes, and start on the next 120 TB of archived data.

### Making Data Suitable For Tape Storage

Because it is a standard, I think I am going to go with LTFS. Copy files to tape, read files from tape. Simple.

Well, there are a few caveats.

* I should only load a tape when I have at least 18.4 GB of uncompressible data I want to archive, or need to retrieve some archived data.
* Files should not be too big because one bit of corruption will make the whole file irretrievable.
* Files should not be too small because small files reduce transfer speeds significantly (possibly below minimum write/read speed) and can impact the life of the tape.
* It would be wise to have some form of error correction.

The torrent file format is not suitable for files stored on tape because tape doesn't allow files to be split into "pieces". The data doesn't necessarily need to be in the same accessible format as that in hot or warm storage because needing to retrieve from tape in the first place is already a time hindrance.

As small files are out, I need something that can bundle up the related files in such a folder. After a bit of dabbling with LFS files, I decided the best options are ```.iso``` for uncompressible files with simple folder structures (i.e. the second group) and ```.7z``` for compressible files and/or folders containing files of various sizes (i.e. the third group).

That deals with the potential issue of files being too small (I've seen a suggestion files being written to an LTFS volume should be at least 5 mebibytes), but not the issue of files being too big and the error correction issue.

#### Data Integrity

Copying files from Media1External (12 TB drive bought Black Friday 2017) to a matching drive (12 TB drive bought after Black Friday 2020), with Media1External eventually containing data that wouldn't fit on the 6 TB Media1, took a long time. Integrity checking the files before I can wipe Media1 and shift Media3 from 4 TB to 6 TB drives is going to take even longer.

Most of the data with integrity checking available on Media1(External) are of the first type: ```.iso``` with a ```.iso.torrent```. As I am going to be integrity checking all the data that is possible to be integrity checked anyway, I considered the possible ways of migrating from integrity checking to integrity checking with error correction. I held off on integrity checking because I decided I would integrity check the data immediately before adding parity files.

The majority of the ISO files are of the single or dual layer DVD type. Most are ISO 9660 rather than UDF. It has been a lot time since I calculated it, but I think the average ISO size was 7.5 gigabytes.

I decided on the following for DVD sized ISO files:

1. If a ```.iso.torrent``` exists, validate the integrity of the ISO.
2. If the ISO is error free, create a ```.iso.par2``` parity file with 10,485,760 byte blocks and 5% recovery data. This will increase the size taken up by such ISOs by about 5.01%.
3. Make a copy of the ```.iso.vol00+01.par2``` and ```.iso.vol01+02.par2``` files in a separate folder. The 3 blocks in these files are at least 0.1% of a DVD-sized ISO and should be enough to fix typical HDD block/sector corruption issues even if the 5% parity data stored with the ISO is corrupt.
4. Copy the 0.1% parity files to a 32 GB flash drive. That flash drive will hold enough parity data to fix bit errors in 960 DVD-sized ISOs (~7.2 tebibytes).
5. Copy the 0.1% parity files from the flash drive to Media1External and perform a parity validation of its copies of the files.

I still need to decide on how I'll store such files on tape, but I'm leaning towards splitting the ISO files into 100 megabyte parts and then creating parity files with 5% redundancy. 10 blocks would be enough to fix an unreadable 100 MB part, and 5% of redundancy is around 30 blocks.

Based on the sizing I can extrapolate suitable split sizes in both directions. At an order of magnitude down, 100-999 megabytes (CD), I would pick 10 megabyte parts. At two orders of magnitude below that, 1-9 megabytes (floppy disk), I would pick 100 kilobyte parts. At an order of magnitude above DVD (10-99 GB, or BD), I would be using 1000 MB parts.

```.par2``` files and their predecessor ```.par``` files are designed for Usenet binary post recovery. As such, most talk of ideal settings are coming from a newsgroup perspective.

For Usenet, the limitations are column width (number of characters in a line) and line height (number of lines in a post/reply). Those limitations dictate a maximum part size (article size in Usenet lingo), and parity files need to (a) recover missing articles, (b) also comply with the Usenet limitations.

For newsgroups then, the recommendations are that parity block sizes be equal to the size of the largest article (which should ideally be the same size as other articles - close to the server's maximum post size), or a multiple of the largest article's size.

Automated parity file sizing in software tends to follow the biggest file suggestion, so if you've split a large file into 1000 mebibyte parts and gone with a 10 mebibyte block size, then each parity file will be a maximum of 100 blocks. Without file splitting the largest parity file could be tens of gigabytes, which isn't a good idea if you're trying to protect against big files becoming unreadable on tape.

### LTO Encryption

The LTO-4 specification added hardware encryption to LTO. Supporting encryption is optional, but drives must recognise encrypted tapes (i.e. an LTO-4 drive that doesn't support encryption might just spit out encrypted tapes). Although it is optional, Wikipedia states that all drive manufacturers have added encryption support. This optional part of the specification can therefore be assumed to be universally implemented on all drives.

LTO encryption is done at the hardware (tape drive) level, and my HP 6250 has an encryption LED on the front. Looking at [the manual](https://support.hpe.com/hpesc/public/docDisplay?docId=emr_na-c05170118#N10012), this LED in combination with the **Ready** LED conveys 6 states:
> * ON: At power ON
> * OFF: The drive is idle and there is no encryption key
> * OFF with **Ready** flashing green: The tape drive is reading/writing unencrypted data or unloading a cartridge
> * ON (Solid blue):
>   * The drive is idle but the encryption key is loaded
>   * The drive is ready to read/write encrypted data
> * ON (Solid blue) with **Ready** flashing green: The drive is reading/writing encrypted data
> * Alternate flashing, blue and amber:
>   * There is an encryption related error
>   * This is cleared after unload executes or successful encryption/decryption resumes

It is probably worth noting that the encryption LED is not included in any of the diagnostic/flash codes which only use the other four LEDs. If the encryption LED is blue and not flashing, an encryption key is loaded into the drive.

LTO uses AES-256 symmetric encryption in AES256-GCM mode. Virtually all of the drive/tape management software makes key management (and therefore encryption) a paid option. To me this doesn't make sense as proper offsite storage would almost certainly entail encrypting the data before even thinking about taking it offsite.

[STENC](https://github.com/scsitape/stenc) (GPL-2.0 License) is a Linux tool for LTO encryption, with a Windows derivative called [LTOEnc](https://github.com/VulpesSARL/LTOEnc) (AGPL-3.0 License) also available.

STENC doesn't appear to have an option to use a key directly, requiring the key to be stored in a file. I will have to look into that as I don't intend to have keys stored in files. What I am instead thinking of doing in terms of key management is using something from the world of cryptocurrencies: hierarchical deterministic wallets.

I am going to cover encryption in the page [[LTO-Encryption-Keys]] as it will need some thinking through, working out how to correctly implement some Bitcoin/SatoshiLabs Improvement Protocols (BIPs/SLIPs), a number of tests (I will effectively be creating a specification), and a new GitHub project implementing the specification.

The issue I have with LTOEnc is the licence: creating a derivative work would require my work using the AGPL licence, as would anything derived from my work. I'm not a fan of using such licences on my code unless I have no choice, and I do have a choice that doesn't involve paying for a single machine API licence or using an infectious licence.

### SCSI

The Windows Driver Kit (WDK) includes sample code (MS-PL licensed) for using SPTI (SCSI Pass Through Interface). HP's manual for my LTO drive is so long it is split into 5 volumes:

1. Hardware Integration
2. Software Integration Guide
3. Host Interface Guide
4. Specifications
5. UNIX, Linux and OpenVMS Configuration Guide

Volume 3 is 273 pages and details all of the SCSI CDB commands the HP 6250 drive understands, and building spti.exe from the WDK and running ```spti Tape0``` from an administrative command prompt returns information about my tape drive. Further, ```scsi.h``` included in ```spti.c``` has structs for ```_SECURITY_PROTOCOL_IN``` (SPIN) and ```_SECURITY_PROTOCOL_OUT``` (SPOUT) from SPC-4, which I assume is backwards-compatible with the SPC-3 standard supported by my drive. ```SPOUT``` is the command used to load an encryption key into an LTO drive.

The LTO organisation claims that hardware encryption is as simple as sending a 256-bit symmetric encryption key to a drive. It has been 21 years since I last connected a SCSI device to a computer, and I have never really directly communicated with hardware - my GPU dabbling has used APIs like DirectWrite and DirectX. To speak to the tape drive, I need to learn how to read SCSI CDB definitions and how to communicate using them.

The problem with SCSI is that it is old and that consumer devices standardised on IDE/PATA, SATA, and USB. That means there are much fewer tutorials, videos, and guides for SCSI/SAS than there are for SATA. That is compounded by the fact we're wanting to talk to the drive rather than use a tool to talk to the drive, so "how to" is going to give limited Google results.

#### SPTI Sample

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