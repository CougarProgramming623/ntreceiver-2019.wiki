## Compiler Flags
- `-mcpu=cortex-a8`
- `-O3`

add from: https://community.arm.com/developer/tools-software/tools/b/tools-software-ides-blog/posts/arm-cortex-a-processors-and-gcc-command-lines

http://meseec.ce.rit.edu/551-projects/fall2014/2-2.pdf

CMAKE command run:
```
cmake -D CMAKE_BUILD_TYPE=RELEASE -D ENABLE_NEON=ON -D ENABLE_VFPV3=ON -D BUILD_TESTS=OFF -D INSTALL_PYTHON_TESTS=OFF -D OPENCV_ENABLE_NONFREE=ON -D CMAKE_SHARED_LINKER_FLAGS="-latomic" ..
```

Instructions for compiling: https://www.pyimagesearch.com/2017/10/09/optimizing-opencv-on-the-raspberry-pi/