# Loading
Loading may most used Component on the website,you may use it when you need to block user action
# Basic Usage
```html
<!DOCTYPE html>
<html>
   <body>
     <wb-loading name="round-rotate" global="wb"show="true"></wb-loading>
   </body>
   <script src="web-ui.umd.js"></script>
   <script>
    new WebUI() // new WebUI('wb-loading') will only import the loading 
    setTimout(()=>{
      window.wb.show=false
     },3000)
   </script>
</html>

```
# Props
PropsName|type|Default Value|allowed Value|Description
---|--|---|---|---|
name|String|round-rotate|round-rotate|loading style name|
global|String|wbLoadingInstance|any String|the global variable name ref to instance|
show|Boolean|true|true,false|control the loading show or hide|

# Process
- [x] fullScreen  
- [x] show the text  
- [x] change background color    
- [x] change the color of animation  
- [x] small block background color  
- [x] show or hide by global var  
- [ ] support custom loading  
- [ ] props validators
# Doc is being competed.