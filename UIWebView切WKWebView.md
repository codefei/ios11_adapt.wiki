ios11可以通过`WKURLSchemeHandler`提供的方法去处理自定义scheme的请求

```
- (void)webView:(WKWebView *)webView startURLSchemeTask:(id <WKURLSchemeTask>)urlSchemeTask {
    NSURL* url = urlSchemeTask.request.URL;    
    // Construct NSURLResponse, should set MIMEType

    [urlSchemeTask didReceiveResponse:response];
    [urlSchemeTask didReceiveData:data];
    [urlSchemeTask didFinish];
}

- (void)webView:(WKWebView *)webView stopURLSchemeTask:(id <WKURLSchemeTask>)urlSchemeTask {
}
```