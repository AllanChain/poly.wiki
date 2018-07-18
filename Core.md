# core.py
In this file, basic classes are defined.
- commonPoly
- poly
- [Rect](#rect)
## Rect
Although `pygame` has a full-featured Rect class, I still defined it in my `core.py` in case users who did not install pygame to use.The class mainly include rect collision to support rough collision test in class `poly` and class `PolyGroup`in `tile.py`.Here is an simple example:
```python
>>> from poly import Rect
>>> myrect=Rect((0,0,50.0,50.0))# creating a Rect whose topleft is (0,0) and 50 width and 50 height
>>> myrect.xywh
(0, 0, 50.0, 50.0)
>>> myrect.wh
(50.0, 50.0)
>>> myrect.iwh # integer width and height ,for GUI use
(50, 50)
>>> myrect.center
(25.0, 25.0)
>>> myrect.icenter # integer center
(25, 25)
>>> myrect.collide((25,25))
True
>>> myrect.collide((25,60))
False
```
And several major functions are listed here:
- `__init__(rect)`
> The rect is a tuple formatted as `(topleftx,toplefty,width,height)`
- `xywh(...)`
> This just return the `rect` you passed while initiating
- `(i)wh(...)`
> This return a tuple as `(width,height)`
> 
> And if i is provided, it will return an integer
- `(i)center(...)`
> This return a tuple as `(centerx,centery)`
> 
> And if i is provided, it will return an integer
- `collide(point)`
> The point provided must be a tuple formatted as `(x,y)`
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
    base1=poly(n=6,r=40,topleft=(10,50))
    base2=poly(n=8,r=40,topleft=(100,50))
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
            if event.type==MOUSEBUTTONDOWN:
                po=pg.collide(event.pos)
                print(pg.get_neibors_by_num(pg.coord_to_num(po)))
                print(po)
main()
```
