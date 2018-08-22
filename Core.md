# core.py
In this file, basic classe [Polygon](#polygon) and function [poly](#poly) are defined.
## Polygon
## poly
Let us have a look at a demo to figure out how it works fast
```python
from poly import poly
from poly import PolyGroup,ComboGroup
import pygame
from pygame.locals import *
import time
pygame.init()
DIS=pygame.display.set_mode((200,200))
def main():
    base1=poly(n=6,r=40,topleft=(10,10))
    base2=poly(n=8,size=40,center=(100,140),lie=False)
    FontObj=pygame.font.SysFont('stliti',20)
    for p in (base1,base2):
        pygame.draw.polygon(DIS,(255,255,255),p.points,2)
        x=0
        for i in p.points:
            text=FontObj.render(str(x),True,(0,255,255))
            _rect=text.get_rect()
            _rect.center=i
            DIS.blit(text,_rect)
            x+=1
        pygame.draw.rect(DIS,(255,255,5),p.rect.xywh,2)
    pygame.image.save(DIS,'demo_img2.jpg')
    pygame.display.update()
    while True:
        time.sleep(0.2)
        for event in pygame.event.get():
            if event.type==QUIT:
                pygame.quit()
                return
main()
```
- Output:
- ![demo_img](https://github.com/AllanChain/poly/wiki/demo_img2.jpg)
### Step-by-step
The only whay to create a regular polygon is to use function `poly`
```
    Parameters
    ----------
    n : int
        The number of edges the polygon has
    r : int or float, optional
        The radius of the circumscribed circle
    size : int or float, optional
        The length of a side. At least one of `r` and `size` should be specified. Will use r if both are provided
    topleft : tuple(int,int), optional, default (0,0)
        The topleft point of the outer square of the polygon
    center : tuple(int,int), optional
        The center of the outer square of the polygon. If both topleft and center are provided, only uses center.
    lie : bool, optional, default True
        whether the polygon lies
    start_rad : int or float, optional
        Strongly specify the angle in rad where the first point starts. Ignore lie if provided
    rotate_rad : int or float, optional
        Weakly specify the angle in rad where the first point starts. Add it on lie if provided

    Returns
    -------
    poly_obj : Polygon
        The Polygon object you required
```
As an example, let's have a look at the way we create polygons above.
```
    base1=poly(n=6,r=40,topleft=(10,10))
    base2=poly(n=8,size=40,center=(100,140),lie=False)
```
You see, parameter `n` must be specified, and it's up to you to choose `r` or `size` to tell the size of the polygon; choose `topleft` or `center` to tell the position.
