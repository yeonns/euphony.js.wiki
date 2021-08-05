Welcome to the euphony.js wiki!

### Chrome SharedArrayBuffer issue
Reference: https://developer.chrome.com/blog/enabling-shared-array-buffer/  
1) Request a token for your origin.  
https://developer.chrome.com/origintrials/#/view_trial/303992974847508481

2) Add the token to your pages. There are two ways to do that:
Add a <meta> tag to the head of each page. For example, this may look something like: 
```
<meta http-equiv="origin-trial" content="TOKEN_GOES_HERE">
```
If you can configure your server, you can also add the token using an Origin-Trial HTTP header. The resulting response header should look something like: Origin-Trial: TOKEN_GOES_HERE  

My token: Ao2Hvo8MsE/g+JG2Q8N2/oOnPvuBOCYun/Dc4Vq9k2Al4Ze2X12ZQCHihSFST+Db5FprGMeXKWctcl/tuIj7YQgAAABgeyJvcmlnaW4iOiJodHRwOi8vbG9jYWxob3N0Ojg4ODciLCJmZWF0dXJlIjoiVW5yZXN0cmljdGVkU2hhcmVkQXJyYXlCdWZmZXIiLCJleHBpcnkiOjE2Mzk1MjYzOTl9  


npmjs token
7298e451-785c-438c-9ca4-c33b32aa6d09