`function a(){`
   `return new Promise((res,rej)=>{`
     `setTimeout((t)=>{`
       `console.log('a')`
       `res();`
     `},2000)`
   `})`
`}`

 `function b(){`
   `return new Promise((res,rej)=>{`
     `setTimeout((t)=>{`
      `console.log('b')`
      `res();`
     `},2000)`
   `})`
`}`

`function c(){`
  `return new Promise((res,rej)=>{`
     `setTimeout((t)=>{`
      `console.log('c')`
       `res();`
     `},2000)`
   `})`
`}`

`a().then(`
  `(succ)=>{`
     `b() `
   `}).then(`
   `(succ)=>{`
     `c() `
  `}).then(`
   `(succ)=>{`
     `console.log('fine') `
   `})`
`Output expected:`
 `a`
 `b`
 `c`
`fine`

`Real output:`
 `a`
 `fine`
 `b`
 `c`