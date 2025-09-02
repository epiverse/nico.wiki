## text to indexed text rows
```javascript
txt = await(await fetch('https://raw.githubusercontent.com/epiverse/nico/refs/heads/main/Electronic%20path%20data%20example(Sheet1).csv')).text()
rows=txt.split(/\r\n/).slice(0,-1) // blank tail removed
rows=rows.map(function(row){return {txt:row,report_id:row.match(/[\w]+/)[0]}})
```
