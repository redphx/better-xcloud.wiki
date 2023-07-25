## Workaround for "Force high-quality codec" setting

You're no longer needed to change User-Agent since you can just use the "Force high-quality codec" setting.  

If your browser doesn't support the this setting, try changing User-Agent to:  
```
Mozilla/5.0 (SMART-TV; LINUX; Tizen 7.0) AppleWebKit/537.36 (KHTML, like Gecko) 94.0.4606.31/7.0 TV Safari/537.36
```
This will change your device to a Samsung TV running Tizen OS. It *might* improve the stream quality.  

## Other options

Change User-Agent to:
```
Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36 Edg/114.0.1823.67
```
This will trick xCloud into thinking you're using Edge browser on desktop.  

Other options (only do one of these):  
  - Add ` smarttv` to switch to Smart TV layout.  
  - Add ` Xbox;` to become an Xbox console.  
  - Add ` 36102dd3-6953-45f6-8b48-031fb95e0e0d` to become a Logitech G Cloud device.  
  - Add ` 0ed22b6f-b61d-41eb-810a-a1ed586a550b` to become a Razer Edge device.  
