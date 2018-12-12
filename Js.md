`var fnP = (fn)=>{`

  `return new Promise((res,rej)=>{`

    `fn().then(`

      `(succ)=>{`

        `ret()`

      `}`

    `).catch(`

      `(err)=>{`

        `rej()`

      `}`

    `)`

  `})`

`}`


`var fnPNoRes = (fn)=>{`

  `return new Promise((res,rej)=>{`

    `fn()`

    `ret()`

  `})`

`}`