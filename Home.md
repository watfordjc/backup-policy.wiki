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