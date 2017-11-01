# Explain how to call ReshowComponent static function (calculateState and getStores)

In your class
   * https://github.com/react-atomic/reshow/blob/master/ui/organisms/ReshowRealTimeComponent.jsx#L24-L29
```
        let superData;
        if (super.constructor.calculateState) {
            superData = super.constructor.calculateState(prevState);
        } else {
            superData = super.calculateState(prevState);
        }
```

After Babel compile
```
        var superData = void 0;
        if (_ReshowComponent.constructor.calculateState) {
            superData = _ReshowComponent.constructor.calculateState(prevState);
        } else {
            superData = _ReshowComponent.calculateState.call(this, prevState);
        }   

```
