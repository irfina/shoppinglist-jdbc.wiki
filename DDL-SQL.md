Welcome to the shoppinglist-jdbc wiki!

```
CREATE TABLE daftarbelanja (
  id BIGSERIAL,
  tanggal TIMESTAMP NOT NULL,
  judul VARCHAR(256) NOT NULL,
  PRIMARY KEY (id)
);

CREATE TABLE daftarbelanjadetil (
  daftarbelanja_id BIGINT,
  nourut INTEGER NOT NULL,
  namabarang VARCHAR(512) NOT NULL,
  jml REAL NOT NULL DEFAULT 1,
  satuan VARCHAR(64) NOT NULL DEFAULT '',
  memo VARCHAR(512),
  FOREIGN KEY(daftarbelanja_id) REFERENCES daftarbelanja(id) ON UPDATE CASCADE ON DELETE CASCADE,
  PRIMARY KEY(daftarbelanja_id, nourut)
);
```