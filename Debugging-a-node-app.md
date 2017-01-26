Saibaba Vinayakaya Namaha! Saraswati devi
------- ------------------ --------------

On June 24, 2016, [Paul Irish](https://github.com/sameeri/People/blob/master/Paul%20Irish.md) published a medium post https://medium.com/@paul_irish/debugging-node-js-nightlies-with-chrome-devtools-7c4a1b95ae27#.ult7rej91

The gist is: 

> Node apps can be now debugged more intuitively, with a familiar interface - The chrome developer tools.

> How? Have node > 6 and start your app with the --inspect switch

To debug your node app, start the app with a `--inspect` switch.

```sh
> node app.js --inspect
```

The app should start running but we should also see a URL which begins with

> chrome-devtools://..

This URL can be just copied and pasted in a chrome instance.

And voila we should have the developer tools, access to all the source files and the common debug environment. (That is, if you do know how to debug in the chrome dev. tools)

This is possible with the [Chrome debugger protocol](https://developer.chrome.com/devtools/docs/debugger-protocol)



