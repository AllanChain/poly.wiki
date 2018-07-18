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