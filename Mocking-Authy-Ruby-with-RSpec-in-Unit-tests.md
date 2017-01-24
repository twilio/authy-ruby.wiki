
> Note: if anybody has better way to mock the authy-ruby, please help to document.  
> Thanks

---

For feature and integration tests, there is another workaround, instead of mocking Authy, you can mock the whole `HTTP` requests with [`webmock`](https://github.com/bblimke/webmock) and [`vcr`](https://github.com/vcr/vcr). VCR will record all the responses and will use `webmock` to replay the recordings. The first few examples will be slower(only if you have no previous recorded fixture data) and after that will be fast like a bullet train. 

See this for more info https://cbabhusal.wordpress.com/2017/01/24/mock-http-using-vcr-with-rspec-mock-authy-rails/