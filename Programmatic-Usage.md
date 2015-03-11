Server

[![GoDoc](https://godoc.org/github.com/jpillora/chisel/chiseld/server?status.svg)](https://godoc.org/github.com/jpillora/chisel/chiseld/server)

``` go
func makeServer() (*chiselserver.Server, error) {
	s, err := chiselserver.NewServer("foobar", "")
	if err != nil {
		return nil, err
	}
	s.Info = false
	s.Debug = false
	err = s.Start("0.0.0.0", "2002")
	if err != nil {
		return nil, err
	}
	return s, nil
}
```

Client

[![GoDoc](https://godoc.org/github.com/jpillora/chisel/chisel-forward/client?status.svg)](https://godoc.org/github.com/jpillora/chisel/chisel-forward/client)

``` go
func makeClient() (*chiselclient.Client, error) {
	c, err := chiselclient.NewClient("foobar", "localhost:2002", "2001:2003")
	if err != nil {
		return nil, err
	}
	c.Info = false
	c.Debug = false
	c.Start()
	if err != nil {
		return nil, err
	}
	return c, nil
}
```