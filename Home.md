## COPY PASTA

/home/admi/go/bin/golangci-lint run $gopackages


```go
       [{
		input:  "SELECT ST_AsText(ST_GeomCollFromWKB(0x010100000000000000000022400000000000002240))",
		output: "select ST_AsText(st_geometrycollectionfromwkb(0x010100000000000000000022400000000000002240)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_GeomCollFromWKB(multistring, 4326))",
		output: "select ST_AsText(st_geometrycollectionfromwkb(multistring, 4326)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_GeomCollFromText(multistring, 4326, 'axis-order=lat-long'))",
		output: "select ST_AsText(st_geometrycollectionfromtext(multistring, 4326, 'axis-order=lat-long')) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_GeomFromWKB(@geom))",
		output: "select ST_AsText(st_geometryfromwkb(@geom)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_GeomFromWKB(@geom, 4326))",
		output: "select ST_AsText(st_geometryfromwkb(@geom, 4326)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_GeomFromWKB(@multistring, 4326, 'axis-order=lat-long'))",
		output: "select ST_AsText(st_geometryfromwkb(@multistring, 4326, 'axis-order=lat-long')) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_MultilinestringFromWKB(@multistring))",
		output: "select ST_AsText(st_multilinestringfromwkb(@multistring)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_MultilinestringFromWKB(@multistring, 4326))",
		output: "select ST_AsText(st_multilinestringfromwkb(@multistring, 4326)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_MultilinestringFromWKB(0x01050000000200000001020000000200000000000000000024400000000000002440000000000000264000000000000026400102000000020000000000000000002240000000000000224000000000000024400000000000002440, 4326, 'axis-order=lat-long'))",
		output: "select ST_AsText(st_multilinestringfromwkb(0x01050000000200000001020000000200000000000000000024400000000000002440000000000000264000000000000026400102000000020000000000000000002240000000000000224000000000000024400000000000002440, 4326, 'axis-order=lat-long')) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_LinestringFromWKB(@line))",
		output: "select ST_AsText(st_linestringfromwkb(@line)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_LinestringFromWKB(@line, 4326))",
		output: "select ST_AsText(st_linestringfromwkb(@line, 4326)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_LinestringFromWKB(@line, 4326, 'axis-order=lat-long'))",
		output: "select ST_AsText(st_linestringfromwkb(@line, 4326, 'axis-order=lat-long')) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_PointFromWKB(@point))",
		output: "select ST_AsText(st_pointfromwkb(@point)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_PointFromWKB(@point, 4326))",
		output: "select ST_AsText(st_pointfromwkb(@point, 4326)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_MultiPointFromWKB(@multipoint))",
		output: "select ST_AsText(st_multipointfromwkb(@multipoint)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_MultiPointFromWKB(@multipoint, 4326))",
		output: "select ST_AsText(st_multipointfromwkb(@multipoint, 4326)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_MultiPointFromWKB(@multipoint, 4326, 'axis-order=lat-long'))",
		output: "select ST_AsText(st_multipointfromwkb(@multipoint, 4326, 'axis-order=lat-long')) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_MultiPolygonFromText(@g))",
		output: "select ST_AsText(st_multipolygonfromtext(@g)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_MultiPolygonFromText(@g, 4326))",
		output: "select ST_AsText(st_multipolygonfromtext(@g, 4326)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_MultiPolygonFromText(@g, 4326, 'axis-order=lat-long'))",
		output: "select ST_AsText(st_multipolygonfromtext(@g, 4326, 'axis-order=lat-long')) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_PolygonFromText(@g))",
		output: "select ST_AsText(st_polygonfromtext(@g)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_PolygonFromText(@g, 4326))",
		output: "select ST_AsText(st_polygonfromtext(@g, 4326)) from dual",
	}, {
		input:  "SELECT ST_AsText(ST_PolygonFromText(@g, 4326, 'axis-order=long-lat'))",
		output: "select ST_AsText(st_polygonfromtext(@g, 4326, 'axis-order=long-lat')) from dual",
	}]

```