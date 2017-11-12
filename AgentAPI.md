json
```
{
  body: [
    {
      id: number,
      name: string,
      dialogs: [
        {
          id: number,
          trigger: {
            listen: string,
          },
          action: {
            talk: string,
          },
          behaviors: [
            {
              id: number,
              behavior: string
              next_dialog_id: number
            },
            {
              id: number,
              behavior: string
              next_dialog_id: number
            },
          ]
        }, 
        {
          id: number,
          trigger: string,
          action: string,
          behavior: [         ]
        }, 
      ],
      explanation: string
      experiments: [experiment ids, ]
    }
  ]
}
```