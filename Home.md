# Welcome to the Balamu wiki!

"Balamu" is [Sinhala](https://en.wikipedia.org/wiki/Sinhalese_language) slang, with a meaning of watching something. Balamu Video Tool is video comparison tool written purely in Java which can be ported to any JVM supported hardware.

# Features

1. Ability compare the PSNR of frames in YUV format.   
   
   Example usage

   ~~~bash
     java -jar blamuvideotool.jar -if reference_image1.yuv -if2 reference_image2.yuv -psnr -f number_of_frames
   ~~~
