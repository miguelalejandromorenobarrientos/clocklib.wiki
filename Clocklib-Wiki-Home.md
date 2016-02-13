This _js_ library adds customizable analog/digital clocks easily to your webpage. only works in **HTML5**.

To add clocks into your webpage, simply follow these steps

1) Add the javascript file to your page:

_`<script src="clocklib_v0.1.js"/></script>`_

2) Initialize a **Clock** instance and use **startStop** method:

_`var clock = new Clock( 50 );  // refresh rate in millis`_ 

_`clock.startStop();`_

3) Add a **canvas** with class **clockClass** and use the customizable attributes:

_`<canvas class="clockClass" width="300" height="100"`_
    _`data-color="#ff5"`_
    _`data-background="black, red, green, blue, black"`_
    _`data-font-family="comic sans ms"`_
    _`data-type="digital"`_
    _`data-gradient="0,0,0,100">`_
    _`Canvas not sopported. Update browser.`_
_`</canvas>`_
