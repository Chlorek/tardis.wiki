## class noise
Like all sources of noise, it derives from noise_source.  

This class generally consists of noise generator function, literally takes one number as seed and
produces chaotic output - always the same for given seed.  
As noise is two-dimensional there are two coordinates X and Y, and for seed we need one value - here comes
pairing function which let's say combines them together. By default Tardis uses algorithm known as cantor pairing
function. It is literally pairing function as it uniquely assigns two numbers (with respect for order) to one number.  
Thanks to this function noise looks like... well unpredictable noise. Sometimes however we may want to exploit this
property to achieve some desired patterns (more about this in Custom pairing function page).

## Constructor
```c++
noise(int16_t min, int16_t amplitude, float magnification, pairing_functor pair_func = cantor_pairing)
```
The first argument defines minimum value of noise output.  
Amplitude is not literally amplitude, actually it tells generator how many different values should be generated, for
example amplitude=3 with min=0 gives 3 possible outputs: 0, 1 and 2.  
The 3rd argument is magnification which defines how magnified your noise will be, with magnification=10 you will get 10x10 big squares of the same value.  
The last argument is optional and accepts function with following signature
```c++
int64_t (const int16_t& x, const int16_t& y)
```

## Example
```c++
tardis::noise noise(0, 255, 25);
for(int x = 0; x < 500; ++x)
    for(int y = 0; y < 500; ++y)
        image.setPixel(x, y, noise.at(x, y));
```
In this example image and its method setPixel() are fictional, but if it works it would produce following output:
>image goes here