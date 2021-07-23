Statistics

```
$ npm run console
> await g.init()
> await g.Form.count()
1422092
> await g.db.query(`select count(distinct word) from form`)
157914
> await g.Form.xqb().select("COUNT(DISTINCT Form.word)", "c").getRawOne()
```