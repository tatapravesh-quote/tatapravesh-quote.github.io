# tatapravesh-quote.github.io

The address vendors use for the TATA Pravesh quotation form: <https://tatapravesh-quote.github.io/>

`index.html` is the form page itself. It sends its requests to the Google Apps Script web app, which saves quotations in the Google Sheet.

Don't edit `index.html` here. It is built from `apps-script/src` in the main project repo (private) by `apps-script/scripts/site.mjs`. Change the source there, then run `npm run deploy`, which updates the web app and republishes this page. GitHub Pages serves the new version within a minute or two.
