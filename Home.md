## Status
Be able to run the following OGL application:
* off-screen rendering
  * simple triangle: https://github.com/yuq/gfx/tree/master/gbm-surface
  * vertex shader uniform: https://github.com/yuq/gfx/tree/master/gbm-surface-move
* on-sreen rendering: https://github.com/enunes/mesa-test-programs/blob/master/gbm-bo-test.c

## Tested on
* Allwinner A20/H3

## TODO
### mesa
* Newly refined GP compiler needs optimization, code size can be ~40% smaller compared to close source driver output, main problem should be creating too many moves but too few reg load/store
* Mesa renderonly lib support, Erico is working on it
* PP compiler needs more optimization, current implementation just make each calculation a new instruction, but PP ISA allows multi calculation in the same instruction
* multi varying support, current implementation assumes we only have a single varying (gl_Position), command stream setup need be implemented for multi varying support, yuq is working on it
* PP uniform support, command stream need be setup for PP uniform
* texture support, both PP compiler and command stream need be changed
* command stream setup for other OGL purpose like clear, blend, depth, and etc.
### kernel
* New memory management for non-continuous buffer object
* New task scheduler which can create a per OGL context fence context
* DRM syncobj support
* Power management

## Done
### mesa
* GP compiler needs re-fine so that we can guarantee the vertex shader compilation succeed, Connor Abbott think out a new algorithm which should work
### kernel
* PRIME export support

## Reference
* Lima offical site: https://limadriver.org/
* compiler: https://gitorious.org/open-gpu-tools/cwabbotts-open-gpu-tools/