### How to add
Versions 1.x was accessing the sensors data via the window object directly. Versions 2.x uses FullTilt project for this layer. So there are changes when adding gyronorm.js

For production I suggest to add the minified version. It also contains the FullTilt and the polyfill for Promises.

    <script src="<path_to_js_files>/gyronorm.min.js"></script>

If you want to use the un-minified version of gyronorm.js, you need to add FullTilt and polyfill for Promises manually.

    <script src="<path_to_js_files>/promise.min.js"></script>
    <script src="<path_to_js_files>/fulltilt.min.js"></script>
    <script src="<path_to_js_files>/gyronorm.js"></script>