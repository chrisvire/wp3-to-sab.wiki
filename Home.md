
[Microsoft Photo Story 3](http://www.microsoft.com/en-us/download/details.aspx?id=11132) creates slideshows using digital photos.  [Ken Burns Effects](http://en.wikipedia.org/wiki/Ken_Burns_effect), audio, and text are added to produce a WMV that can be viewed on Windows and mobile devices.

This format was considered binary until it was discovered that it is actually a [Cabinet file format](http://en.wikipedia.org/wiki/Cabinet_%28file_format%29), an archive file format for Windows.

The [wp3 file format](http://file.org/extension/wp3) is a Cab file with the following contents:
* project.xml
* narrationX.wav
* X.txt
* X.{jpg,png}
* SoundTrackY.mp3

Where X is 0 to <MSPhotoStoryPrjoct visualUnitCount> - 1

Where Y is 0 to number of sound tracks -11

The project.xml defines the document with the following XML structure:

    <MSPhotoStoryProject xmlns="MSPhotoStory" schemaVersion="2.0" defaultImageDuration="5" visualUnitCount="X">
      <VisualUnit duration="5" type="1">
        <Narration path="narration0.wav"/>
        <Image path="0.jpg" width="" height="" noNarration="0" useManualDuration="-1">
          <Edit>
            <TextOverlay text="  The Good Samaritan" verticalAlignment="0" horizontalAlignment="1" fontReferenceWidth="312" fontReferenceHeight="234">
              <Font faceName="Microsoft Sans Serif" width="0" height="-27" weight="700" strikeout="0" italic="0" underline="0" charset="0" clipprecision="2" escapement="0" orientation="0" outprecision="3" pitchandfamily="34" quality="1" color="0"/>
            </TextOverlay>
          </Edit>
          <Motion workingImageWidth="360" workingImageHeight="270">
            <Rect upperLeftX="16" upperLeftY="13" width="324" height="243" weight="100"/>
            <Rect upperLeftX="16" upperLeftY="13" width="324" height="243" weight="100"/>
          </Motion>
          <MusicTrack type="1" useManualDuration="0" duration="1">
            <SoundTrack comments="Music-Guitar-string 1min 10s.mp3" path="SoundTrack0.mp3" />
          </MusicTrack>
        </Image
      </VisualUnit>

    </MSPhotoStoryProject>

[Here](https://drive.google.com/open?id=0ByDMfZ-FJZsQcC00SlNpbVFvYkk) are some Sample files (requires SIL Google Drive account).