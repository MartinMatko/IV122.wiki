## Newtonov fraktál
### 5 iterácii Newtonovej metódy
![](https://github.com/MartinMatko/IV122/blob/master/images7/newton5.png)
### 10 iterácii Newtonovej metódy
![](https://github.com/MartinMatko/IV122/blob/master/images7/newton10.png)
### 30 iterácii Newtonovej metódy
![](https://github.com/MartinMatko/IV122/blob/master/images7/newton30.png)
### Odtieň šedej farby zodpovedá počtu krokov nutných na dosiahnutie výsledku s maximálnou odchýlkou 0.01. 
Čím vyšší počet krokov, tým svetlejšia farba
![](https://github.com/MartinMatko/IV122/blob/master/images7/newtonStepsPower3.png)
### Použitá rovnica z^6 - 1
![](https://github.com/MartinMatko/IV122/blob/master/images7/newtonPower6.png)
### A znovu ofarbenie podľa počtu krokov
![](https://github.com/MartinMatko/IV122/blob/master/images7/newtonStepsPower6.png)

##  Mandelbrotova množina
### 3 iterácie Zatiaľ iba zdeformovaná elipsa
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrot3((-2, 1), (-1.5, 1)).png)
### 10 iterácii Množina začína nadobúdať tvar
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrot10((-2, 1), (-1.5, 1)).png)
### 30 iterácii Dostávame uspokojivý výsledok v relatívne krátkom čase
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrot30((-2, 1), (-1.5, 1)).png)
### 50 iterácii Oproti predošlej už takmer nevidno rozdiely
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrot50((-2, 1), (-1.5, 1)).png)
### Zafarbenie množiny podľa vzdialenosti konštanty c od nuly
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredByC((-2, 1), (-1.5, 1)).png)
### Zafarbenie množiny podľa vzdialenosti premennej z od nuly. Vidíme, že aj farby sa teraz rekurzívne opakujú.
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredByZ((-2, 1), (-1.5, 1)).png)
### Pre vyhladenie farieb mimo množinu som sa inšpiroval nasledovným: 
https://linas.org/art-gallery/escape/smooth.html
                smooth = steps + 1 - math.log(math.log(abs(z) + 1)) / math.log(2)
                image.putpixel((i, j), hsv2rgb(smooth / 30, 1, 1))
### Vyhladenie podľa z
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredSmoothOnZ((-2, 1), (-1.5, 1)).png)

### Vyhladenie podľa predchádzajúceho z
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredSmoothOnZP((-2, 1), (-1.5, 1)).png)

### Vyhladenie podľa rozdielu z a predchádzajúceho z
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredSmoothOnZ-ZP((-2, 1), (-1.5, 1)).png)

### Rovnica z^2 + c^4
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredZZCCCC.png)
### Zoom na intervaly (-0.76, 0.1) na X-ovej osi a (-0.74, 0.12) na Y-ovej osi
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredZoom((-0.76, 0.1), (-0.74, 0.12)).png)
### Zoom na intervaly (-1.9, -1.6) na X-ovej osi a (-0.3, 0.3) na Y-ovej osi
![](https://github.com/MartinMatko/IV122/blob/master/images7/mandelbrotColouredZoom((-1.9, -1.6), (-0.3, 0.3)).png)

## Juliove množiny
### 
![](https://github.com/MartinMatko/IV122/blob/master/images7/.png)
### 
![](https://github.com/MartinMatko/IV122/blob/master/images7/.png)
### 
![](https://github.com/MartinMatko/IV122/blob/master/images7/.png)
### 
![](https://github.com/MartinMatko/IV122/blob/master/images7/.png)
