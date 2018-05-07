Easy way to use cgimap + Rails port

JOSM: configure http://localhost:31337/api as API endpoint + run through OAuth setup steps

Use https://github.com/zerebubuth/openstreetmap-cgimap/blob/master/lighttpd.conf as a template, with the following changes:

```

server.modules = ( "mod_access", "mod_rewrite", "mod_fastcgi",  "mod_proxy" )

$HTTP["request-method"] == "POST" {
  url.rewrite-once = (

    "^/api/0\.6/changeset/[[:digit:]]+/upload.*$" => "/dispatch.map",
  )
}

$HTTP["url"] =~ "^/(?!dispatch\.map)" {
    proxy.server = ( "" => ( ( "host" => "127.0.0.1", "port" => "3000" ) ) )
}


```