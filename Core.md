# core.py
In this file, basic classes are defined.
- commonPoly
- poly
- Rect
## Rect
Although `pygame` has a full-featured Rect class, I still defined it in my `core.py` in case users who did not install pygame to use.The class mainly include rect collision to support rough collision test in class `poly` and class `PolyGroup`in `tile.py`.Here is an simple example: