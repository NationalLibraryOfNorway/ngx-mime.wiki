For help getting started with a new Angular app, check out the
[Angular CLI](https://cli.angular.io/).

For existing apps, follow these steps to begin using Angular Material.

## Step 1: Install Mime

```bash
npm install --save @nationallibraryofnorway/ngx-mime
```

## Step 2: Install Angular Material

```bash
npm install --save @angular/material
```

## Step 3: Install Angular CDK

```bash
npm install --save @angular/cdk
```

## Step 4: Install Angular Flex Layout

```bash
npm install --save @angular/flex-layout
```

## Step 5: Animations

Mime depend on the Angular animations module in order to be able to do
more advanced transitions. If you want these animations to work in your app, you have to
install the `@angular/animations` module and include the `BrowserAnimationsModule` in your app.

```bash
npm install --save @angular/animations
```

```ts
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';

@NgModule({
  ...
  imports: [BrowserAnimationsModule],
  ...
})
export class LibraryAppModule { }
```

If you don't want to add another dependency to your project, you can use the `NoopAnimationsModule`.

```ts
import { NoopAnimationsModule } from '@angular/platform-browser/animations';

@NgModule({
  ...
  imports: [NoopAnimationsModule],
  ...
})
export class LibraryAppModule { }
```

## Step 6: Import the component modules

Import the NgModule for the component: 

```ts
import { MimeModule } from '@nationallibraryofnorway/ngx-mime';

@NgModule({
  ...
  imports: [MimeModule],
  ...
})
export class LibraryAppModule { }
```

Be sure to import the Mime module _after_ Angular's 
`BrowserModule`, as the import order matters for NgModules.

## Step 7: Gesture Support

Mime rely on
[HammerJS](http://hammerjs.github.io/) for gestures. In order to get the full feature-set of these
components, HammerJS must be loaded into the application.

You can add HammerJS to your application via [npm](https://www.npmjs.com/package/hammerjs), a CDN
(such as the [Google CDN](https://developers.google.com/speed/libraries/#hammerjs)), or served
directly from your app.

To install via npm, use the following command:
```bash
npm install --save hammerjs
```

After installing, import it on your app's root module.
```ts
import 'hammerjs';
```

## Step 8: Add Material Icons

load the icon font [Material Design Icons](https://material.io/icons/) in your `index.html`.

```html
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
```

## Step 9: Add openseadragon

```bash
npm install --save openseadragon
```

Add "../node_modules/openseadragon/build/openseadragon/openseadragon.min.js" to the scripts tag in  .angular-cli.json

## Step 10: Add d3

```bash
npm install --save d3
```

## Step 11: Add Mime Viewer to the component

```html
<mime-viewer [manifestUri]="manifestUri" [canvasIndex]="canvasIndex" [q]="q" [config]="config" (viewerModeChanged)="onViewerModeChanged($event)"></mime-viewer>
```
| Name  | Description |
| ------------- | ------------- |
| @Input()<br>manifestUri: string  | Must be the uri to your manifest file  |
| @Input()<br>canvasIndex: number  | The initial canvas within the sequence to display  |
| @Input()<br>q: string  | Content search query string  |
| @Input()<br>config: MimeViewerConfig  | config  |
| @Output()<br>viewerModeChanged: MimeViewerMode  | Emits when an page mode event is fired  |
| @Output()<br>canvasChanged: number  | Emits when an canvas change event is fired  |
| @Output()<br>qChanged: string  | Emits when an content search query change event is fired  |
| @Output()<br>manifestChanged: MimeManifest  | Emits when an Manifest change event is fired  |

`MimeViewerConfig`

* **attributionDialogEnabled**: boolean (true)
* **attributionDialogHideTimeout**: number (-1 meaning no timeout)
* **navigationControlEnabled**: boolean (true)
* **preserveZoomOnCanvasGroupChange**: boolean (false)
* **startOnTopOnCanvasGroupChange**: boolean (false)
* **initViewerMode**: ViewerMode (ViewerMode.PAGE)
* **ajaxWithCredentials**: boolean (false) - Whether to set the withCredentials XHR flag for AJAX requests to a IIIF Image Server
* **loadTilesWithAjax**: boolean (false) - Whether to load tile data using AJAX requests to a IIIF Image Server
* **ajaxHeaders**: any - A set of headers to include when making AJAX requests to a IIIF Image Server
* **crossOriginPolicy**: string|boolean - Valid values are 'Anonymous', 'use-credentials', and false

### Add headers


```js
  public config = new MimeViewerConfig({
    loadTilesWithAjax: true,
    ajaxHeaders: {
      'Authentication': 'Bearer MY_AUTH_TOKEN'
    }
  });

```


```html
<mime-viewer [manifestUri]="manifestUri" [config]="config"></mime-viewer>
```

### Internationalization

The labels can be customized by providing your own instance of MimeViewerIntl. Or use one of the predefined:

* MimeViewerIntlNoNb (Norwegian bokmål)

`
  providers: [
    { provide: MimeViewerIntl, useClass: MimeViewerIntlNoNb }
  ],
`

## Appendix: Configuring SystemJS

If your project is using SystemJS for module loading, you will need to add `@nationallibraryofnorway/ngx-mime`
to the SystemJS configuration:

```js
System.config({
  // existing configuration options
  map: {
    // ...
    '@nationallibraryofnorway/ngx-mime': 'npm:@nationallibraryofnorway/ngx-mime/bundles/ngx-mime.umd.js',
    // ...
  }
});
```