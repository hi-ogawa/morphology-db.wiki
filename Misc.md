Queries

```
$ npm run console
> await g.init()
> await g.Form.count()
1422092
> await g.db.query(`select count(distinct word) from form`)
[ { 'count(distinct word)': 146350 } ]
> await g.Form.xqb().select("COUNT(DISTINCT Form.word)", "c").getRawOne()
{ c: 146350 }
> await g.Form.xqb().select("Form.word", "w").addSelect("COUNT(*)", "c").groupBy("w").orderBy("c", "DESC").limit(10).getRawMany()
[
  { w: ',', c: 110935 },
  { w: '.', c: 74690 },
  { w: 'в', c: 42385 },
  { w: 'и', c: 37775 },
  { w: '"', c: 22440 },
  { w: '-', c: 18631 },
  { w: 'на', c: 18626 },
  { w: 'не', c: 17789 },
  { w: 'с', c: 12344 },
  { w: 'что', c: 12276 }
]
```