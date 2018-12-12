`function a(){`\n
  `return new Promise((res,rej)=>{`\n
    `setTimeout((t)=>{`\n
      `console.log('a')`\n
      `res();`\n
    `},2000)`\n
  `})`\n
`}`\n
\n
`function b(){`\n
  `return new Promise((res,rej)=>{`\n
    `setTimeout((t)=>{`\n
      `console.log('b')`\n
      `res();`\n
    `},2000)`\n
  `})`\n
`}`\n
\n
`function c(){`\n
  `return new Promise((res,rej)=>{`\n
    `setTimeout((t)=>{`\n
      `console.log('c')`\n
      `res();`\n
    `},2000)`\n
  `})`\n
`}`\n
\n
`a().then(`\n
  `(succ)=>{`\n
    `b() `\n
  `}).then(`\n
  `(succ)=>{`\n
    `c() `\n
  `}).then(`\n
  `(succ)=>{`\n
    `console.log('fine') `\n
  `})`\n