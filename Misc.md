Queries

```
$ npm run console
> await g.init()
> await g.Form.count()
1422092
> await g.db.query(`select count(distinct word) from form`)
157914
> await g.Form.xqb().select("COUNT(DISTINCT Form.word)", "c").getRawOne()
{ c: 157914 }
> await g.Form.xqb().select("Form.word", "w").addSelect("COUNT(*)", "c").groupBy("w").orderBy("c", "DESC").limit(10).getRawMany()
[
  { w: ',', c: 110935 },
  { w: '.', c: 74690 },
  { w: 'в', c: 36816 },
  { w: 'и', c: 35034 },
  { w: '"', c: 22440 },
  { w: '-', c: 18631 },
  { w: 'на', c: 17213 },
  { w: 'не', c: 16840 },
  { w: 'что', c: 11627 },
  { w: 'с', c: 11463 }
]
```