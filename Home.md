Welcome to the OricVGA32 wiki!

Documentation for V1.0

To compile, use the following configuration (I use a 1.0.6 espressif arduino ide with Vs Code)

<img src="https://user-images.githubusercontent.com/16445297/164302815-e0d41d5e-cdbc-4c09-95ba-545aa5789b3a.png" width="500" />

CTRL-ALT-BACKSPACE : reset Oric

F11 toggle tape informations : tapes are 512KB max long (circa 45 minutes tape), can have 64 parts.

When loaded, a tape is in memory ans should be manually saved back.

<img src="https://user-images.githubusercontent.com/16445297/164298892-18d29f35-5f92-4fd3-9fb0-6a35c1bc4038.jpg" width="500" />

Top line : 
* `T` name of tape file 
* `00` # of part in tape
* `00%` % of tape filled

Bottom line :
* `00` : current tape part under the head 
* `00%` : when reading, % of part read
* `name` : oric side name of part
* `0000` : start address  
* `0000` : end address
* `_` : A means autostart part
* ` ` : B basic, C code , ...
* `n` : byte image part or bit-image (ie for Sceptre of Amnukor)
* `-` : * means tape was changed (to be saved mannually)
* ` ` : RED : write, GREEN : read

F12 toggle tapes load/save/changes ...
 
<img src="https://user-images.githubusercontent.com/16445297/164299112-2a8b843b-030e-45e3-9a4e-2361fef88ec4.jpg" width="500" />

Use up, down arrow keys, pg up, pg down to navigate files, use <backspace> to go one dir up, use <ret> on a dir to enter it 

<ret> on a .tap file load it.

Top line 
* `Delete` : delete | D : delete selected file (with confirmation)
* `spiFs` : F : toggle spiFS (internal FAT part in flash) sdFs (external micro sd card in Fat format)
* `Mnt` : M : mount the selected Filesystem (unmount it when programming the VGA32)
* `mKdir` : K : create a dir (not done)
* `Quik` : Q : toggle quick/normal tape reading (quick patch the rom to load files 10 times faster)
* `-`: : busy indicator (when reading filesystem)

Bottom line 
* `Save` : S : save in memory tape back to the showed name in the current dir
* `Home` : <Home> : rewind tape at start
* `<-` : <<-> : rewind to previous part
* `->` : <->> : rewind to next part
* `End` : E : fast forward to end of tape
* `Cut` : C : delete current part (after confirmation)
* `neW` : W : create an empty tape (after confirmation)
* `Ren` : R : rename the tape (in memory), save it after to write the file back to filesystem
* `-` :  : 

For confirmation :

<img src="https://user-images.githubusercontent.com/16445297/164304124-2dfd3ea5-5b81-4794-99f7-23b241ee9f34.jpg" width="500" />

Y or Enter select Yes; N or Esc select No

<img src="https://user-images.githubusercontent.com/16445297/164304716-e6d9f4ca-280a-4e72-b819-639805c310cb.jpg" width="500" />

