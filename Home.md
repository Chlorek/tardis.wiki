## Welcome to the Tardis - C++ terrain generator Wiki!

## Installation
Library is headers only, so installation is straight forward:
1. Download  
```
git clone https://github.com/Chlorek/tardis.git
```  
or [as .zip file](https://github.com/Chlorek/tardis/archive/master.zip).

2. Copy all headers to directory searched by your compiler or eventually add directly to your project files.
3. Use.

May add *make* for auto-installation soon.

## Classes hierarchy
* noise_source (anything to be used with other noise classes must derive from it)
  * [noise](https://github.com/Chlorek/tardis/wiki/class-noise) (generates square, 2D noise)
    * [smooth_noise](https://github.com/Chlorek/tardis/wiki/class-smooth_noise) (smoothes a bit output of plain noise, nothing fancy)
      * [intrpl_noise](https://github.com/Chlorek/tardis/wiki/class-intrpl_noise) (abbreviation of interpolated noise, this is usually used as height-map generator)
  * [noise_combiner](https://github.com/Chlorek/tardis/wiki/class-noise_combiner) (stores informations about combined noises; result of operations on noise_source objects)
  * [noise_atlas](https://github.com/Chlorek/tardis/wiki/class-noise_atlas) (assigns noises to values from output of another noise; can be used to make biomes)
  * [noise_const](https://github.com/Chlorek/tardis/wiki/class-noise_const) (just a const value)
  * [noise_layered](https://github.com/Chlorek/tardis/wiki/class-noise_layered) (ready to use algorithm combining given noise multiple times using different magnifications with respect for amplitude)
  * [noise_average](https://github.com/Chlorek/tardis/wiki/class-noise_average) (average from results of noise with different magnifications)

## How-to's
Visit pages of classes from hierarchy above for full descriptions and examples.  
To quickly get an idea of how things work it is suggested to read those pages and in that particular order:
1. [noise](https://github.com/Chlorek/tardis/wiki/class-noise)
2. smooth_noise
3. noise_combiner
4. noise_atlas
5. Custom pairing function