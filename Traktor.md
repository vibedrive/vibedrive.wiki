## Root Folder

The default path of the Root Directory is:

- `OS X: Macintosh HD > Users > *Username* > Documents > Native Instruments > Traktor 2.*.*`
- `Win: C: > Users > *Username* > My Documents > Native Instruments > Traktor 2.*.*`

the TRAKTOR Root Directory contains the following files and subfolders:

- collection.nml (file): This is the most important file of the Root Directory as it contains your current Track Collection. TRAKTOR loads this file every time the software is launched. If you perform changes in the Collection / Playlists, the file will be updated when closing the software. The file contains all the information regarding your tracks and their tags, as well as Playlists. It is created when TRAKTOR is launched on your system for the first time.

- Traktor Settings.tsi (file): This files determines the layout of TRAKTOR as well as all user-defined parameters in the TRAKTOR Preferences menu. TRAKTOR loads this file everytime the software is launched. If you perform changes in the Preferences or in the layout of the TRAKTOR user interface, the file will be updated when closing the software. This file is created at the time of launching TRAKTOR for the first time via the Setup Wizard configuration menu.

- Coverart (folder): When a music file (or the folder in which this file is contained) includes cover art information, TRAKTOR extracts this information at the time of import and places it into this folder in order to display the Cover Art in TRAKTOR's Browser.

- History (folder): Contains all History Playlists. A History Playlist contains information on tracks played in a given TRAKTOR session. Each Playlist is generated if more than one track has been played in the Decks, and it is automatically saved when closing TRAKTOR. The History Playlists can be reached via the Explorer > Archive node in TRAKTOR's Browser.


```
  /Backup
  /Coverart
  /History
  /Logs
  /Settings
  /Transients
  collection.nml
  Traktor Settings.tsi
```

#### Files changed when opening Traktor:
- /dummy.dummy
- /dummy

#### Files changed when closing Traktor:
- /Traktor Settings.tsi
- /Backup/Settings/settings_2018y03m10d_13h12m35s.tsi
- /Backup/Settings/settings_2017y12m12d_18h43m56s.tsi
- /Logs/Analytics.offline
- /Traktor Settings.tsi
- /Traktor Settings.tsi
- /Backup/Collection/collection.nml
- /Backup/Collection/collection_2018y03m10d_13h12m38s.nml
- /collectionNew.nml
- /collection.nml
- /Logs/Traktor.log


### `collection.nml`

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<NML VERSION="19">
  <HEAD COMPANY="www.native-instruments.com" PROGRAM="Traktor"></HEAD>
  <MUSICFOLDERS></MUSICFOLDERS>
  <COLLECTION ENTRIES="873">

    <ENTRY MODIFIED_DATE="2017/12/27" MODIFIED_TIME="18672" TITLE="Rohaan - Basketball Court">
      <LOCATION DIR="/:Users/:kareniel/:Music/:iTunes/:iTunes Media/:Music/:Unknown Artist/:Unknown Album/:" FILE="Rohaan - Basketball Court.wav" VOLUME="Macintosh HD" VOLUMEID="Macintosh HD"/>
      <MODIFICATION_INFO AUTHOR_TYPE="user"/>
      <INFO IMPORT_DATE="2017/12/27" FLAGS="8" FILESIZE="26676"/>
    </ENTRY>

    <ENTRY 
      MODIFIED_DATE="2017/12/13" 
      MODIFIED_TIME="443" 
      LOCK="1" 
      LOCK_MODIFICATION_TIME="2017-07-28T00:30:27"
      AUDIO_ID="AMARERERERERERERERERERERERA..." 
      TITLE="Dubstep 1" 
      ARTIST="Loopmasters">
      <LOCATION 
        DIR="/:Users/:kareniel/:Music/:iTunes/:iTunes Media/:Music/:Unknown Artist/:Unknown Album/:" 
        FILE="Rohaan - Basketball Court.wav" 
        VOLUME="Macintosh HD" 
        VOLUMEID="Macintosh HD"/>
      <MODIFICATION_INFO AUTHOR_TYPE="user"/>
      <INFO 
        BITRATE="189720" 
        GENRE="" 
        COMMENT="" 
        COVERARTID="113/R1PI3ZDLWQMLAAASJ4B2AQZXI1ZD" 
        PLAYTIME="193" 
        PLAYTIME_FLOAT="192.078" 
        RELEASE_DATE="2010/1/1" 
        IMPORT_DATE="2017/12/27" 
        FLAGS="8" 
        FILESIZE="26676"/>
      <TEMPO 
        BPM="140" 
        BPM_QUALITY="100">
      </TEMPO>
      <LOUDNESS 
        PEAK_DB="-2.78208" 
        PERCEIVED_DB="0" 
        ANALYZED_DB="-2">
      </LOUDNESS>
      <MUSICAL_KEY VALUE="12"></MUSICAL_KEY>
      <CUE_V2 
        NAME="AutoGrid" 
        DISPL_ORDER="0" 
        TYPE="4" 
        START="52.3159" 
        LEN="0" 
        REPEATS="-1" 
        HOTCUE="0">
      </CUE_V2>
    </ENTRY>
    ...
  </COLLECTION>
  <SETS>...</SETS>
  <PLAYLISTS>
    <NODE TYPE="FOLDER" NAME="$ROOT">
      <SUBNODES COUNT="11">
        <NODE TYPE="PLAYLIST" NAME="playlist_2">
          <PLAYLIST ENTRIES="32" TYPE="LIST" UUID="15408f670ef44842ae669819141ad170">
            <ENTRY>
              <PRIMARYKEY 
                TYPE="TRACK" 
                KEY="Macintosh HD/:Users/:kareniel/:Vibedrive/:Inbox/:Rohaan - Basketball Court.wav"/>
            </ENTRY>
          </PLAYLIST>
        </NODE>
        ...
      </SUBNODES>
    </NODE>
  </PLAYLISTS>
  <SORTING_ORDER PATH="$COLLECTION">
    <SORTING_DATA IDX="27" ORD="0"/>
  </SORTING_ORDER>
  <SORTING_ORDER PATH="This Raw Self Week 1">
    <SORTING_DATA IDX="5" ORD="0"/>
  </SORTING_ORDER>
  <SORTING_ORDER PATH="petitemachine1"/>
</NML>

```

#### AUDIO_ID
```
AMARERERERERERERERERERERERA92ktc3N20taZ9y0ta3NzEtpcsz97e3e3Vvtqt393d
/v3Wnsmd
///////////////////////
/zarYzdzarYp6uqnYqN3arayL3vzp
/qzPv7/5zf393qlsVYu1NWZUI2RWZUI1lYh3KGmrm82Sr
////////////////
/3+
//
/73/
///////
/r
///////
/+
/v7+
//
/v
/4f
/
/f
/5b
/////
/Xx7qbj
///////////////////////////
/+zf
///
/u
///////////
/qiHxoWqiXxoWIyJiJm6eXyKd6VypnNaVyp3QREREREREREREA==

```

---

- [What Files and Folders does TRAKTOR Install on my System?](https://support.native-instruments.com/hc/en-us/articles/210274225-What-Files-and-Folders-does-TRAKTOR-Install-on-my-System-)
