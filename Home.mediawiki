Some code or bash sniplets and useful scripts

== Linux ==
Rename files "from-*.*" to "to-*.*" using Regular Expressions
 for i in *; do mv "$i" "`echo $i | sed "s/from-/to-/"`"; done

Delete files older than 30 days
 find . -mtime +30 | xargs rm
 find . -mtime +30 | xargs rm -Rf (recursive, force = dangerous)

Show "heavy" directories deeper than /this-dir.... ordered by size, show size in Megabytes (M) or Gigabytes (G)
 du -BM /this-dir | sort -nr | head -n 20
 du -BG /this-dir | sort -nr | head -n 20

Number of files in a subdirectory
 find /this-dir -type f | wc -l
 find . -type f | wc -l

List one level of sub directories
 find . -maxdepth 1 -type d

Zip (or zip and move) all files older than x days<br/>
Usage:
 ./zip-all-files-older-than.sh number-of-days [move]

<pre>
#!/bin/sh
# 20121217

if [ $1 ] ; then

  UNTIL="$(date "+%Y%m%d" -d "$1 days ago")"

  if [ $2 ] && [ $2 == move ] ; then
    echo "zip and move all files older than $1 days (until $UNTIL)"
    find . -daystart -mtime +$(($1-1)) | xargs zip -m files-$UNTIL.zip
    ls -lh files-$UNTIL.zip
    df -h
  else
    echo "zip all files older than $1 days (until $UNTIL)"
    find . -daystart -mtime +$(($1-1)) | xargs zip files-$UNTIL.zip
    ls -lh files-$UNTIL.zip
    df -h
  fi

else
   echo zip all files older than n days
   echo Usage: $0 n [move]
fi

exit
</pre>


== MySQL ==
=== MySQL: add database and database user ===
* [https://github.com/owncloud/documentation/pull/168 ownCloud/documentation: add MySQL database and database user]

When you use MySQL or MariaDB, you can create a new database "owncloud" and a new user "ownclouduser" with these lines:

<pre>
shell> mysql -u root -p
mysql> CREATE USER 'ownclouduser'@'localhost' IDENTIFIED BY 'password';
       CREATE DATABASE IF NOT EXISTS owncloud;
       GRANT ALL PRIVILEGES ON owncloud.* TO 'ownclouduser'@'localhost' IDENTIFIED BY 'password';
       FLUSH PRIVILEGES;
       EXIT;
</pre>

=== MySQL dump and zip all databases ===
<pre>
#!/bin/sh

echo dump and zip all databases
# http://serverfault.com/questions/331057/mysqldump-unknown-table-engine-performance-schema
NOW="$(date "+%Y%m%d")"
mysqldump -u root -p --all-databases \
--ignore-table=performance_schema.cond_instances \
--ignore-table=performance_schema.events_waits_current \
--ignore-table=performance_schema.cond_instances \
--ignore-table=performance_schema.events_waits_history \
--ignore-table=performance_schema.events_waits_history_long  \
--ignore-table=performance_schema.events_waits_summary_by_instance \
--ignore-table=performance_schema.events_waits_summary_by_thread_by_event_name \
--ignore-table=performance_schema.events_waits_summary_global_by_event_name \
--ignore-table=performance_schema.file_instances \
--ignore-table=performance_schema.file_summary_by_event_name \
--ignore-table=performance_schema.file_summary_by_instance  \
--ignore-table=performance_schema.mutex_instances \
--ignore-table=performance_schema.performance_timers \
--ignore-table=performance_schema.rwlock_instances \
--ignore-table=performance_schema.setup_consumers \
--ignore-table=performance_schema.setup_instruments \
--ignore-table=performance_schema.setup_timers \
--ignore-table=performance_schema.threads | gzip - > mysqldump-alldatabases_$NOW.gz
</pre>

=== poor men's file encryption e.g. for database dumps ===

Sequence to generate a compressed and encrypted database dump:

<pre>
mysqldump <dbname> -u root -p | gzip - | openssl aes-256-cbc -salt -k <password> -out <dbdump>
</pre>


Example:

<pre>
mysqldump test -u root -p | gzip - | openssl aes-256-cbc -salt -k SeCrEt -out test.gz.aes
</pre>

This creates test.gz.aes. 

To decode this on our server use

<pre>
gunzip <dbdump> --stdout | openssl aes-256-cbc -d -k <password> > <dbname>.sql
</pre>

Example:

<pre>
gunzip test.gz.aes --stdout | openssl aes-256-cbc -d -k SeCrEt > test.sql
</pre>

Import the database dump in MySQL:

<pre>
mysql <dbname> -u root -p < <dbname>.sql
</pre>

or, run the command directly in MySQL:

<pre>
mysql> use <dbname>;
mysql> SOURCE <dbname>.sql
</pre>

== ownCloud ==
=== convert Sqlite to MySQL database ===
Read https://github.com/owncloud/core/issues/5139#issuecomment-28285731 about resulting issues "Failed to update | Multiple primary key for oc_locks table" from the Sqlite to MySQL conversion:
* [http://fabianpeter.de/cloud/owncloud-migrating-from-sqlite-to-mysql/ Convert sqlite to MySQL]


== GnuPG ==

=== GnuPG (gpg) undocumented commands ===
```
# show all built-in options (~320 options)
gpg --dump-options
gpg --dump-options | wc -l

# show the fingerprint of a keyfile without importing it first
# --with-fingerprint is an option, and not a regular command. But the default command (list key data) is used for the keyfile
gpg --with-fingerprint KEYFILE

# show internal key structures
gpg --list-packets KEYFILE
```

=== How to compile GnuPG (gpg) from the github sources ===
This requires automake version 1.11 (see inside the script how to compile automake 1.11).

```
#!/bin/sh

echo clone GnuPG with all dependencies from git and compile

# Before actually starting the compilation, 
# the following two lines can create an ad-hoc backup of the libraries
# with the date-time as part of the backup filename.
# These files can be deleted afterwards if everything went fine.
#
# NOW="$(date "+%Y%m%d")"
# tar -czf git-$NOW.tgz npth libgpg-error libgcrypt libassuan libksba pinentry gnupg

# GnuPG compilation requires automake version 1.11
#
# und vorher dafür sorgen das automake 1.11 installiert ist (als automake-1.11 wie bei Debian). 
# Neuere automakes sind nicht mehr kompatibel
# - die haben einfach die parallel regression tests per default eingeschaltet
# - test und ausschalten kann man das nicht so einfach: ältere automake haben keine Option zum Ausschalten
#
# if not then get and install automake 1.11 using the following steps:
#
# wget http://ftp.gnu.org/gnu/automake/automake-1.11.6.tar.gz
# wget http://ftp.gnu.org/gnu/automake/automake-1.11.6.tar.gz.sig
# wget ftp://ftp.gnu.org/gnu/gnu-keyring.gpg
# gpg --verify --keyring ./gnu-keyring.gpg automake-1.11.6.tar.gz.sig
# tar -xzf automake-1.11.6.tar.gz
# cd automake-1.11.6/
# ./configure 
# make
# AUTOMAKE_SUFFIX=1.11
# check if automake version == 1.11
# automake --version

rm -r npth libgpg-error libgcrypt libassuan libksba pinentry gnupg

for i in npth libgpg-error libgcrypt libassuan libksba pinentry gnupg ; do

  git clone git://git.gnupg.org/$i.git
  # git clone http://git.spodhuis.org/gnupg.org/$i.git
  cd $i
  ./autogen.sh

  if [ $i -eq gnupg ] ; then
    ./configure --enable-maintainer-mode
  else
    ./configure --enable-maintainer-mode
  fi

  make
  make install
  cd ..

done

pkill gpg-agent
```

```
cd /usr/local/src
./make-gnupg.sh

# check the compiled gpg2 version
cd /usr/local/src/gnupg/g10
./gpg2 --version
```

== Enigmail ==
=== How to compile Enigmail for Thunderbird from the sources ===
* see https://admin.hostpoint.ch/pipermail/enigmail-users_enigmail.net/2014-January/001262.html
* for cross-compilation user
```
./configure --host=i686-pc-mingw32
```


== mailvelope ==
* [http://www.mailvelope.com OpenPGP Encryption for Webmail (client-side encryption, encryption in the browser)]
* https://github.com/toberndo/mailvelope

=== How to compile Mailvelope for Firefox from the github sources ===
* see https://github.com/toberndo/mailvelope/pull/140

```
#!/bin/sh

# based on https://github.com/toberndo/mailvelope

NOW="$(date "+%Y%m%d-%H%M%S")"

echo Make a fresh and shallow clone of Mailvelope with all dependencies from git and compile
echo Create a backup of local repositories in mailvelope-$NOW.tgz
tar -czf mailvelope-$NOW.tgz mailvelope addon-sdk

rm -r mailvelope addon-sdk

git clone --depth 1 git://github.com/toberndo/mailvelope.git
cd mailvelope
git submodule init
git submodule update
make build

cd ..
git clone --depth 1 git://github.com/mozilla/addon-sdk.git
cd addon-sdk
source bin/activate

cd ../mailvelope
make dist-ff
```

```
cd /usr/local/src
./make-mailvelope.sh
# check the resulting file
dir /usr/local/src/mailvelope/dist/mailvelope.firefox.xpi 
```

== transcoding and decoding ==
=== OGG => WAV => MP3 ===
<pre>
# script:
# ogg2mp3.sh
ogg123 -d wav x.ogg -f out.wav
ogg123 -d wav x.ogg -f - | lame -q0 -V2 -ms - out.mp3
ogg123 -d wav x.ogg -f - | lame -q0 --b 256 -ms - out.mp3
</pre>

=== WMA (or MP3) => WAV ===
<pre>
# use mplayer!
# script wma2wav.bat
mplayer -vc null -vo null -af resample=44100 -ao pcm:fast -ao pcm:waveheader -ao pcm:file="out.wav" "in.wma"
mplayer -vc null -vo null -af resample=44100 -ao pcm:fast -ao pcm:waveheader -ao pcm:file="out.wav" "in.mp3"
</pre>

=== transcoding ===
Filme transkodieren
* http://www.zoharbabin.com/build-and-install-ffmpeg-and-x264-on-debian-squeeze-the-dumb-guide
* http://ubuntuforums.org/showthread.php?t=1564791
* http://www.ffmpeg.org/documentation.html
```
cat /media/DVD_VIDEO_RECORDER/VIDEO_TS/VTS_01_*.VOB | ffmpeg -i - -strict -2 -vcodec libx264 /work/video_all.mp4
```

<pre>
# transcoding to "-V2 -q0 -ms" example
lame -ms -V2 -q0 -mp3input in.mp3 out.mp3
# -mp3input is default for mp3 input files. so we can use
lame -ms -V2 in.mp3 out.mp3
</pre>

=== play and record streams ===
<pre>
mplayer -vc null -vo null -ao pcm:fast:waveheader:file="out.wav" rtsp://stream4.rbb-online/....
mplayer -dumpstream -dumpfile out.mp3 http://kulturradio.de/livemp3
</pre>

=== AVI => MPEG4 ===
<pre>
ffmpeg -i "video.mpg.AVI" -acodec libfaac -ac 2 -ab 128k -vcodec libx264 -crf 21 -threads 0 "video.mp4"
</pre>
=== extract MP3 audio track from video ===
<pre>
ffmpeg -i "video.mp4" -vn -ar 44100 -ac 2 -ab 192 -f mp3 "audio-track.mp3"
</pre>
=== multiple-file commands ===
<pre>
# for datei in "/videos/*.mpg ; do dx=${datei##*/} ; d=${dx%.} ; ffmpeg -i $datei cat /video/*.VOB | ffmpeg -i - -str
for datei in "/videos/*.mpg ; do dx=${datei##*/} ; d=${dx%.x} ; ffmpeg -i "$datei" -strict -2 -vcodec libx264 "$d" ; done
</pre>

<pre>
ffprobe video.mpg
ffplay video.mpg
</pre>

== PDF tools ==
* see also [http://www.pdflabs.com/docs/pdftk-cli-examples/ PDF Toolkit examples]

Shuffle (collate) two files with 1-sided scans to one 2-sided PDF. The "shuffle" command was introduced in PDFTK 1.44 - October 28, 2010, so you need at least that version (see http://www.pdflabs.com/docs/pdftk-version-history/)
<pre>
pdftk A=1.pdf B=2.pdf shuffle A Bend-1 output collated.pdf
</pre>
file shuffle.bat

Reverse
<pre>
pdftk A=1.pdf cat Aend-1 output reversed.pdf
</pre>
