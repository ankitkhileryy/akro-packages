akro-http

HTTP client for Akro.

INSTALL:
  akro add http

USAGE:
  import http

  async fn main {
    res := await http.get("https://api.example.com/data")
    say res.body
  }

STATUS: Coming in v0.2.0
