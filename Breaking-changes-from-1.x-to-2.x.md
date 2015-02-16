### How to add
Versions 1.x was accessing the sensors data via the window object directly. Versions 2.x uses FullTilt project for this layer. So there are changes when adding gyronorm.js

For production I suggest to add the minified version. It also contains the FullTilt and the polyfill for Promises.

    <script src="<path_to_js_files>/gyronorm.min.js"></script>

If you want to use the un-minified version of gyronorm.js, you need to add FullTilt and polyfill for Promises manually.

    <script src="<path_to_js_files>/promise.min.js"></script>
    <script src="<path_to_js_files>/fulltilt.min.js"></script>
    <script src="<path_to_js_files>/gyronorm.js"></script>

### Instantiating and initialising
Versions 1.x: you had to provide a `ready()` function as a part of the arguments. That function was called when GyroNorm object was ready.

    var args = {ready:ongnReady};
    var gn = new GyroNorm(args);
    var ongnReady = function(){

        // do something here

    }

Versions 2.x: You do not have the `ready()` function. This logic is handled in a promise. Here is the new way of doing it.

    var gn = new GyroNorm();
    gn.init(args).then(function(){

        // do something here

    });

### Options
The options you can pass when initialising has changed.

The following options are removed

    directionAbsolute (replaced by the new orientationBase)
    ready (replaced with the promise logic described above)

The following options are added. You can check the [API Documentation](https://github.com/dorukeker/gyronorm.js/wiki/API-Documentaion) for the default values.

    orientationBase
    screenAdjusted