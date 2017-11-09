# Editing Header Logo Example

If you would like to edit the sidebar header, you can replace the lines in the right-most container.

For example, if you wanted to add sponsor tag lines under the sponsor images [here](http://ccta2018.ieeecss.org/) in [`header-left-bar.php`](https://github.com/bjyurkovich/ieee-conference-web-template/blob/master/header-left-bar.php), you would replace this code (found around [here](https://github.com/bjyurkovich/ieee-conference-web-template/blob/master/header-left-bar.php#L111)): 

```html
<div class="flex flex-wrap logos" style="width: 15%">
   <div class="" style="margin-top:3%;width:100%;height:100px;background:url(images/css.png) no-repeat"> </div>
   <div style="margin-top:1%;width:180px;height:100px;background:url(images/sice-logo.png) no-repeat"></div>
</div>
```
with:
```html
<div class="flex flex-wrap logos" style="width: 15%">
    <div class="" style="margin-top:3%;width:100%;height:100px;background:url(images/css.png) no-repeat"> </div>
    <div style="margin-top:1%;width:180px;height:100px;">Sponsored by IEEE Control Systems Society</div>
    <div style="margin-top:1%;width:180px;height:50px;background:url(images/sice-logo.png) no-repeat"></div>
    <div style="margin-top:1%;width:180px;height:100px;">Technically Co-sponsored by SICE</div>
</div>
```

## Another Way to Look at it:
Another way to look at it is you need to add these lines:
```html
<div class="flex flex-wrap logos" style="width: 15%">
    ...
    <div style="margin-top:1%;width:180px;height:100px;">Sponsored by IEEE Control Systems Society</div>
    ...
    <div style="margin-top:1%;width:180px;height:100px;">Technically Co-sponsored by SICE</div>
</div>
```
in their respective spots.  

You will also need to change the `div` height from `100px` to `50px` on the `sice-logo.png` line:
```html
<div style="margin-top:1%;width:180px;height:50px;background:url(images/sice-logo.png) no-repeat"></div>
```