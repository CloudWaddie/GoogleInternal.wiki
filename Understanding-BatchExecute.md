# IN PROGRESS!

If you want to automate any of Google's APIs you will need to understand the elusive *BatchExecute*. While this might sound quite menacing, it is actually just a simple and efficient way Google internally talks to its servers. Its name comes from two parts:

 - Batch: This is the main thing you need to understand: the API supports calling multiple "functions" in one request. I'll explain how in more detail later.
 - Execute: This is because the APIs main goal is to allow you to execute functions of your choice. BatchExecute is an RPC system.

**So let's get into it!**

For this tutorial, we will dissect a specific request used in Google's Gemini.
Here is the entire request:
```
POST /_/BardChatUi/data/batchexecute?rpcids=otAQ7b&source-path=%2Fapp&bl=boq_assistant-bard-web-server_20260812.16_p0&f.sid=8267369040248154287&hl=en&_reqid=562505&rt=c HTTP/2
Host: gemini.google.com
Cookie: REDACTED
Content-Length: 123
Pragma: no-cache
Cache-Control: no-cache
Sec-Ch-Ua-Full-Version-List: "Not(A:Brand";v="8.0.0.0", "Chromium";v="144.0.7559.60", "Google Chrome";v="144.0.7559.60"
Sec-Ch-Ua-Platform: "Windows"
Sec-Ch-Ua: "Not(A:Brand";v="8", "Chromium";v="144", "Google Chrome";v="144"
Sec-Ch-Ua-Bitness: "64"
Sec-Ch-Ua-Model: ""
Sec-Ch-Ua-Mobile: ?0
X-Same-Domain: 1
Sec-Ch-Ua-Wow64: ?0
Sec-Ch-Ua-Form-Factors: "Desktop"
Sec-Ch-Ua-Arch: "x86"
X-Goog-Ext-73010989-Jspb: [0]
Sec-Ch-Ua-Full-Version: "144.0.7559.60"
Content-Type: application/x-www-form-urlencoded;charset=UTF-8
X-Goog-Ext-525001261-Jspb: [1,null,null,null,null,null,null,null,[4,5,6,8],null,null,null,null,null,null,null,"595F5E5B-1AF0-498F-BAF4-57C25C196FAB"]
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/144.0.0.0 Safari/537.36
Sec-Ch-Ua-Platform-Version: "19.0.0"
Accept: */*
Origin: https://gemini.google.com
X-Browser-Channel: stable
X-Browser-Year: 2026
X-Browser-Validation: PHzxKQDW1JU+MpcuUrBanuCqlLI=
X-Browser-Copyright: Copyright 2026 Google LLC. All Rights reserved.
X-Client-Data: CKmdygEItevKAQiVocsBCIWgzQEIkM6UMBjzm88BGIa7zwE=
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: https://gemini.google.com/
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Priority: u=1, i

f.req=%5B%5B%5B%22otAQ7b%22%2C%22%5B%5D%22%2Cnull%2C%22generic%22%5D%5D%5D&at=ADR5zaoDthqAvilkqvLL5TZmFElW%3A1786693901932&
```

Let's start by examining the URL portion.
`/_/BardChatUi/data/batchexecute?rpcids=otAQ7b&source-path=%2Fapp&bl=boq_assistant-bard-web-server_20260812.16_p0&f.sid=8267369040248154287&hl=en&_reqid=562505&rt=c`

It seems to be in this format: `/_/<AppName>/data/batchexecute?rpicids=<rpcIds>source-path=<pathInBrowser>&bl=<nameAndVer>&f.sid=<64-bit integer that updates on every page load - More on this later>&hl=<lang>&_reqid=<requestId>&rt=<responseType>`

I will expand on this in a second.

Now let's look at the request body (note, the request body and query params are interchangable! you can place them anywhere and it will work the same. pretty cool!):
```
f.req=[[["otAQ7b","[]",null,"generic"]]]&at=ADR5zaoDthqAvilkqvLL5TZmFElW:1786693901932&
```

First, at is an XSRF mitigation pattern. This is NOT required for unauthenticated endpoints as it is tied to the user's google account and the time. I haven't really looked into this yet, but I'm hoping it is possible to do using plain old math.
f.req is an array which is like an array of the payloads you are sending for each function. You can imagine it like this:
```
type RPC struct {
    ID        string            // RPC endpoint ID
    Args      []interface{}     // Arguments for the call
    Index     string            // "generic" or numeric index
    URLParams map[string]string // Request-specific URL parameters
```

So how do I get the app name, the version, "at", etc...???

The solution is to use WIZ. WIZ is one of google's frameworks they use for building apps. There will be a script tag with data-id="_gd" loaded and window.WIZ_global_data inside set to an array with well the data.
Here are the relevant keys (unlikely to change, same across all apps):
qwAQke — The app name.
cfb2h — The version value.
FdrFJe — The f.sid value.
SNlM0e — The at value.

Now request id:
> The first ID your client sends should be a random four digits, with 100,000 added onto it with each subsequent request. For example: 1234 , 101234 , 201234 , and so on. This is likely for spam and abuse detection, or to track the order of requests.

> In my experience, the server really doesn’t care about this value. You can give it a random six-digit number each time and it will behave normally. If you want to be a little more stealth, though, it wouldn’t hurt to use this pattern.

Now RPCIDs are obfuscated but there is a neat little way to get them. I'll go into more detail on this in another wiki page.


Now for the payload:
```
[ // The whole thing
    [ // All of the requests
        [ // Envelope 1
            "rptSGc", // RPC ID!
            "[[\"c8351307351755208604\"]]", // Payload 1
            null, // ALWAYS null
            "1" // Order of payloads
        ],
        [ // Envelope 2
            "xxXxX",
            "[[\"payload_data_goes_here\"]]", // Payload 2
            null,
            "2"
        ]
    ]
]
```

This is a better look at an example of it.

Now the response will look like:
```
HTTP/2 200 OK
Content-Type: application/json; charset=utf-8
Vary: Sec-Fetch-Dest, Sec-Fetch-Mode, Sec-Fetch-Site
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: Mon, 01 Jan 1990 00:00:00 GMT
Date: Fri, 14 Aug 2026 07:51:45 GMT
Content-Disposition: attachment; filename="response.bin"; filename*=UTF-8''response.bin
X-Content-Type-Options: nosniff
Permissions-Policy: ch-ua-arch=*, ch-ua-bitness=*, ch-ua-full-version=*, ch-ua-full-version-list=*, ch-ua-model=*, ch-ua-wow64=*, ch-ua-form-factors=*, ch-ua-platform=*, ch-ua-platform-version=*
Cross-Origin-Resource-Policy: same-site
Content-Security-Policy: require-trusted-types-for 'script';report-uri /_/BardChatUi/cspreport
Accept-Ch: Sec-CH-UA-Arch, Sec-CH-UA-Bitness, Sec-CH-UA-Full-Version, Sec-CH-UA-Full-Version-List, Sec-CH-UA-Model, Sec-CH-UA-WoW64, Sec-CH-UA-Form-Factors, Sec-CH-UA-Platform, Sec-CH-UA-Platform-Version
Cross-Origin-Opener-Policy: same-origin-allow-popups
Server: ESF
X-Xss-Protection: 0
X-Frame-Options: SAMEORIGIN
Server-Timing: l2gfet4t7; dur=115, gfet4t7; dur=621
Set-Cookie: SIDCC=AKEyXzVQ1jjA4jaB7dM59ELx4fGmfM_FoaKTpBZ7VymphyR5m2zjTELmVwca3_F1PxQeM9Ikfw; expires=Sat, 14-Aug-2027 07:51:45 GMT; path=/; domain=.google.com; priority=high
Set-Cookie: __Secure-1PSIDCC=AKEyXzVByTZpKg6Y9iF28BlNoJuk1Mzt6M-eHGbvOdy42wOit1OBF2aLXqdiWWUk7-9LJrFhr0Y; expires=Sat, 14-Aug-2027 07:51:45 GMT; path=/; domain=.google.com; Secure; HttpOnly; priority=high
Set-Cookie: __Secure-3PSIDCC=AKEyXzVN15SASRpmBmuBZmlU5cd5dpgo21HOF-SHFoJj3WmF5rH3rHO-V-KxavErEJRtS0dYTfw; expires=Sat, 14-Aug-2027 07:51:45 GMT; path=/; domain=.google.com; Secure; HttpOnly; priority=high; SameSite=none
Set-Cookie: SIDCC=AKEyXzU7vOGQaAEcJRYwtSGb2mKtDu_bXakieqkEu8IIFu3cyM64KmCBnSSIFJp-O0JyvhbYig; expires=Sat, 14-Aug-2027 07:51:45 GMT; path=/; domain=.google.com; priority=high
Set-Cookie: __Secure-1PSIDCC=AKEyXzWMehkGSZUr11ZfEy4qlGO619EJF-qbrns2NjcyMceiA6BzEyDIxhBckvTVo9YAcBZ6Qro; expires=Sat, 14-Aug-2027 07:51:45 GMT; path=/; domain=.google.com; Secure; HttpOnly; priority=high
Set-Cookie: __Secure-3PSIDCC=AKEyXzUeciBgRPiBgCtlLf2AR5zB3ra8qzdDj_QDAxic0PSBKEWkYwylaZ1qSW-HTahxofXUlDg; expires=Sat, 14-Aug-2027 07:51:45 GMT; path=/; domain=.google.com; Secure; HttpOnly; priority=high; SameSite=none
Alt-Svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000

)]}'

6366
[["wrb.fr","otAQ7b","[1,[false,null,false],false,null,null,null,true,null,null,null,null,null,false,false,null,[[\"8c46e95b1a07cecc\",\"Flash-Lite\",\"Fastest answers\",[2,140,3,4,5,6,135,7,8,62,9,10,11,231,66,98,99,100,64,12,97,55,111,72,73,74,0,18,20,22,25,54,127,129,61,86,95,87,88,91,51,71,139,80,82,229,117,13,26,28,60,184,69,68,70,92,112,94,150,96,103,105,107,116,124,204,133,185,166,136,142,143,144,149,154,164,159,161,165,170,177,179,183,209,181,186,189,190,191,200,201,225,239],2,null,[\"1bc6b5d98741cd3d\",\"1a43ad63cc8a7f9a\",\"7daceb7ef88130f5\",\"418ab5ea040b5c43\",\"a8236212c11d3a06\",\"f299729663a2343f\",\"948b866104ccf484\",\"cf84a01064f3134f\",\"35609594dbe934d8\",\"5bf011840784117a\",\"e051ce1aa80aa576\",\"cf41b0e0dd7d53e5\",\"1d44b34bcaa1c04d\",\"933eaa010f672fd8\",\"7ca48d02d802f20a\",\"f8f8f5ea629f5d37\",\"9c17b1863f581b8a\",\"1acf3172319789ce\",\"71c2d248d3b102ff\",\"9ec249fc9ad08861\",\"fbb127bbb056c959\",\"56fdd199312815e2\",\"9d60dfae93c9ff1f\",\"8d0a10ea18d92099\",\"852fc722e6249d28\"],true,\"FlashLitePaidV2Rollout\",1,\"Flash-Lite\",\"3.5 Flash-Lite\",\"Fastest answers\",null,null,true,\"FlashLitePaidV2Rollout\",6,[\"https://fonts.gstatic.com/s/i/short-term/release/googlesymbols/bolt/default/24px.svg\",true],\"3.5 Flash-Lite\"],[\"56fdd199312815e2\",\"Flash\",\"All-around help\",[2,140,3,4,5,6,135,7,8,62,9,10,11,231,66,98,99,100,64,12,97,55,111,72,73,74,0,18,20,22,25,54,127,129,61,86,95,87,88,91,50,51,71,139,80,82,229,117,13,26,28,60,184,69,68,70,92,112,94,150,96,103,105,107,116,124,204,133,185,166,136,142,143,144,149,154,164,159,161,165,170,177,179,183,209,181,186,189,190,191,200,201,225,239],2,null,[\"1bc6b5d98741cd3d\",\"1a43ad63cc8a7f9a\",\"7daceb7ef88130f5\",\"418ab5ea040b5c43\",\"a8236212c11d3a06\",\"f299729663a2343f\",\"948b866104ccf484\",\"cf84a01064f3134f\",\"35609594dbe934d8\",\"5bf011840784117a\",\"e051ce1aa80aa576\",\"933eaa010f672fd8\",\"7ca48d02d802f20a\",\"f8f8f5ea629f5d37\",\"9c17b1863f581b8a\",\"1acf3172319789ce\",\"71c2d248d3b102ff\",\"9ec249fc9ad08861\",\"fbb127bbb056c959\",\"9d60dfae93c9ff1f\",\"8d0a10ea18d92099\",\"852fc722e6249d28\",\"797f3d0293f288ad\"],true,\"Flash3p7\",20,\"Flash\",\"3.7 Flash\",\"All-around help\",null,null,true,\"Flash3p7\",1,[\"https://fonts.gstatic.com/s/i/short-term/release/googlesymbols/bolt/default/24px.svg\",true],\"3.7 Flash\"],[\"e6fa609c3fa255c0\",\"Pro\",\"Advanced math \\u0026 code\",[2,140,3,4,135,7,8,62,9,10,11,231,66,98,99,100,64,12,97,55,111,72,73,74,0,18,20,22,25,54,127,129,61,86,95,87,88,91,50,51,71,139,80,82,229,117,13,26,28,60,32,184,69,68,70,92,112,94,150,96,103,105,107,116,124,204,133,185,166,136,142,143,144,149,154,164,159,161,165,170,177,179,183,209,181,186,189,190,191,200,201,225,239],2,null,[\"9d8ca3786ebdfbea\",\"797f3d0293f288ad\"],false,\"\",4,\"Pro\",\"3.1 Pro\",\"Advanced math \\u0026 code\",null,null,false,\"\",3,[\"https://fonts.gstatic.com/s/i/short-term/release/googlesymbols/graph_6/default/24px.svg\",true],\"3.1 Pro\"]],[8,0,38],[2,140,3,4,5,6,135,7,8,62,9,10,11,231,66,98,99,100,64,12,97,55,111,72,73,74,15,0,18,20,22,23,25,54,127,129,61,86,95,87,88,91,50,51,71,139,80,82,229,117,13,26,28,60,32,184,69,68,70,92,112,94,150,96,103,105,107,116,124,204,133,185,166,136,142,143,144,149,154,164,159,161,165,170,177,179,183,209,181,186,189,190,191,200,201,225,239],\"\",[[1,124,2,\"Sources\",\"Sources\",\"https://fonts.gstatic.com/s/i/short-term/release/googlesymbols/add/default/24px.svg\",\"Choose one or more sources\",[[1,124,true,\"Search\",null,[\"https://fonts.gstatic.com/render/v1/Google+Symbols/24px/google.svg?var\\u003dopsz,wght@24,300\",true],null,278132],[3,124,null,\"Gmail\",null,[\"https://fonts.gstatic.com/render/v1/Google+Symbols/24px/gmail.svg?var\\u003dopsz,wght@24,300\",true],null,278130],[4,124,null,\"Drive\",null,[\"https://fonts.gstatic.com/render/v1/Google+Symbols/24px/drive.svg?var\\u003dopsz,wght@24,300\",true],null,278131],[12,124,null,\"Chat\",null,[\"https://fonts.gstatic.com/render/v1/Google+Symbols/24px/google_chat.svg?var\\u003dopsz,wght@24,300\",true],null,278557]],1,278129,[\"https://fonts.gstatic.com/s/i/short-term/release/googlesymbols/add/default/24px.svg\",true]],[1,133,3,\"Files\",\"Files\",\"https://fonts.gstatic.com/s/i/short-term/release/googlesymbols/upload/default/24px.svg\",null,null,4,278128,[\"https://fonts.gstatic.com/s/i/short-term/release/googlesymbols/upload/default/24px.svg\",true]],[11,185,5,\"Video gallery\",\"Video gallery\",null,null,null,13,316868,[\"https://fonts.gstatic.com/render/v1/Luminous+Symbols/24px/add_image.svg?var\\u003dopsz,wght@24,300\",true],null,null,3,3],[11,185,1,\"Aspect ratio\",\"Aspect ratio\",null,\"Aspect ratio\",[[16,185,true,\"Landscape (16:9)\",null,[\"https://fonts.gstatic.com/render/v1/Luminous+Symbols/24px/crop_16_9.svg?var\\u003dopsz,wght@24,300\",true],null,316863],[17,185,null,\"Portrait (9:16)\",null,[\"https://fonts.gstatic.com/render/v1/Luminous+Symbols/24px/crop_9_16.svg?var\\u003dopsz,wght@24,300\",true],null,316864]],12,316870,[\"https://fonts.gstatic.com/render/v1/Luminous+Symbols/24px/aspect_ratio.svg?var\\u003dopsz,wght@24,300\",true],null,null,3,1]],\"\",[\"Personal Intelligence\",\"Personalize chat if helpful\",\"Don't personalize this chat\",\"https://fonts.gstatic.com/render/v1/Luminous+Symbols/28px/personal_recommendations.svg?var\\u003dopsz,wght@28,260\",true,true],[true],null,[\"plus_policy\",[[[\"\",6,false,null,\"Flash-Lite\",\"Fastest answers\",null,true,\"FlashLitePaidV2Rollout\",null,true,\"FlashLitePaidV2Rollout\",\"3.5 Flash-Lite\"],[[1,\"Standard\",\"Best for most questions\",false,\"Gemini\",\"Flash-Lite\",\"Flash-Lite\"],[2,\"Extended thinking\",\"Complex problem solving\",false,\"Flash-Lite\",\"Extended\",\"Flash-Lite\",\"Extended\"]],1],[[\"\",1,false,null,\"Flash\",\"All-around help\",null,true,\"Flash3p7\",null,true,\"Flash3p7\",\"3.7 Flash\"],[[1,\"Standard\",\"Best for most questions\",false,\"Gemini\",\"Flash\",\"Flash\"],[2,\"Extended thinking\",\"Complex problem solving\",false,\"Flash\",\"Extended\",\"Flash\",\"Extended\"]],1],[[\"\",3,false,null,\"Pro\",\"Advanced math \\u0026 code\",null,false,null,null,false,null,\"3.1 Pro\"],[[1,\"Standard\",\"Best for most questions\",false,\"Gemini\",\"Pro\",\"Pro\"],[2,\"Extended thinking\",\"Complex problem solving\",false,\"Pro\",\"Extended\",\"Pro\",\"Extended\"]],1]]]]",null,null,null,"generic"]]
57
[["di",112],["af.httprm",112,"6319074124834067256",24]]
26
[["e",4,null,null,6463]]
```
This is just the length then newline then response.

## Sources:
https://kovatch.medium.com/deciphering-google-batchexecute-74991e4e446c
My own research
Lots of google's repos (THIS IS A GOOD TIP!!! USE THIS!)