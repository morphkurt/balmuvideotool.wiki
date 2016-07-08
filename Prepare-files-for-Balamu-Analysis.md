# Preparing the video files for balamu

## Prepare the source file

~~~bash
ffmpeg -i /path_to_file/source.mxf -f rawvide -pix_fmt yuv420p /mnt/qa/balamu/source/source_[w]x[h].yuv
~~~

## Prepare the encoded file

~~~bash
ffmpeg -i /path_to_file/output_[vendor]_[codec]_[bitrate]_[w]x[h].mp4 -f rawvide -pix_fmt yuv420p /mnt/qa/balamu/table/output_[vendor]_[codec]_[bitrate]_[w]x[h].yuv
~~~

## Compare the two files

~~~bash
balamu -if1 /mnt/qa/balamu/source/source_[w]x[h].yuv -if2 /mnt/qa/balamu/table/output_[vendor]_[codec]_[bitrate]_[w]x[h].yuv -psnr -f <number of frames to compare> -w [w] -h [h] > /mnt/qa/balamu/results/output_[vendor]_[codec]_[bitrate]_[w]x[h].csv
~~~

## Identify frame misalignment

Sometimes the frames are note completely aligned between the source and the encoded file. To ensure frames are aligned you can manually extract the same image from the source and post encoded file. Balamu allows the funcationality by

~~~bash
balamu -if1 /mnt/qa/balamu/source/source_[w]x[h].yuv -if2 /mnt/qa/balamu/table/output_[vendor]_[codec]_[bitrate]_[w]x[h].yuv -image -f <number of frames to compare> -w [w] -h [h] -o output.png
~~~

PNG image for given frame number is created on both `/mnt/qa/balamu/source/` and `/mnt/qa/balamu/table/`
