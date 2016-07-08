# Some handy scripts to bulk process

~~~bash
#!/bin/bash
version=`date +%s`
test_name=funckytown
source_file=/mnt/qa/source/source-samplesourcefile-1920x1080.yuv
encode_location=/mnt/qa/encoded/raw
ffmpeg_bin=/usr/bin/ffmpeg
declare -a resolutions=(1280x720 1024x576 640x360)

prepare-source

function prepare-source {
     
     mkdir $encode_location/$test_name
     for r in resolutions
     do
       $ffmpeg_bin -i $source_file -f rawvideo -pix_fmt yuv420p -s $r $encode_location/$test_name/$version/source-$r.yuv
     done 
} 

~~~