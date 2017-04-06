## Newtonov fraktál
### 5 iterácii Newtonovej metódy
![](https://github.com/MartinMatko/IV122/blob/master/images7/newton5.png)
### 10 iterácii Newtonovej metódy
![](https://github.com/MartinMatko/IV122/blob/master/images7/newton10.png)
### 30 iterácii Newtonovej metódy
![](https://github.com/MartinMatko/IV122/blob/master/images7/newton30.png)
### Odtieň šedej farby zodpovedá počtu krokov nutných na dosiahnutie výsledku s maximálnou odchýlkou 0.01. Čím vyšší počet krokov, tým svetlejšia farba
![](https://github.com/MartinMatko/IV122/blob/master/images7/newtonStepsPower3.png)
### Použitá rovnica z^6 - 1
![](https://github.com/MartinMatko/IV122/blob/master/images7/newtonPower6.png)
### Rovnica z^6 - 1 Zoom
![](https://github.com/MartinMatko/IV122/blob/master/images7/newtonZoom.png)
### A znovu ofarbenie podľa počtu krokov
![](https://github.com/MartinMatko/IV122/blob/master/images7/newtonStepsPower6.png)

##  Mandelbrotova množina
### 3 iterácie Zatiaľ iba zdeformovaná elipsa
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrot3.png)
### 10 iterácii Množina začína nadobúdať tvar
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrot10.png)
### 30 iterácii Dostávame uspokojivý výsledok v relatívne krátkom čase
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrot30.png)
### 50 iterácii Oproti predošlej už takmer nevidno rozdiely
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrot50.png)
### Zafarbenie množiny podľa vzdialenosti konštanty c od nuly
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredByC.png)
### Zafarbenie množiny podľa vzdialenosti premennej z od nuly. Vidíme, že aj farby sa teraz rekurzívne opakujú.
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredByZ.png)
### Pre vyhladenie farieb mimo množinu som sa inšpiroval nasledovným: 
https://linas.org/art-gallery/escape/smooth.html

    smooth = steps + 1 - math.log(math.log(abs(z) + 1)) / math.log(2)
    image.putpixel((i, j), hsv2rgb(smooth / 30, 1, 1))
### Vyhladenie podľa z
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredSmoothOnZ.png)

### Vyhladenie podľa predchádzajúceho z
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredSmoothOnZP.png)

### Vyhladenie podľa rozdielu z a predchádzajúceho z
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredSmoothOnZ-ZP.png)

### Rovnica z^2 + c^4
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredZZCCCC.png)
### Zoom na intervaly (-0.76, 0.1) na x-ovej osi a (-0.74, 0.12) na y-ovej osi
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredZoom.png)
### Zoom na intervaly (-1.9, -1.6) na x-ovej osi a (-0.3, 0.3) na y-ovej osi
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredZoom1.png)

## Juliove množiny
### a=0.3; b=0.01
![](https://github.com/MartinMatko/IV122/blob/master/images7/julia0.3b=0.01.png)
### a=0.3; b=0.1
![](https://github.com/MartinMatko/IV122/blob/master/images7/julia0.3b=0.1.png)
### a=-0.3; b=0.7
![](https://github.com/MartinMatko/IV122/blob/master/images7/julia-0.3b=0.7.png)
### a=-0.5; b=0.5
![](https://github.com/MartinMatko/IV122/blob/master/images7/julia-0.5b=0.5.png)
### a=0; b=0.8 Zoom
![](https://github.com/MartinMatko/IV122/blob/master/images7/julia0b=0.8.png)
### a=0; b=0.9
![](https://github.com/MartinMatko/IV122/blob/master/images7/julia0b=0.9.png)
### a=0; b=0.-9
![](https://github.com/MartinMatko/IV122/blob/master/images7/julia0b=-0.9.png)
