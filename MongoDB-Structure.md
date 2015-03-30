Here is the documentation about the structure of our MongoDB.

## Organisations

``` js
{
    name: "HEIG-VD",
    projects: [{
        name: "BitCoin Minner",
        description: "Show your support!\nGive us money by minning BitCoins!",
        hidden: false
    }]
}
```

## Shaders

``` js
{
    file: /* CollectionFS ref */,
    'project-id': "55158a82a64a921c65cf9558",
    'initial-range': [0, 500, 100], // [from, to, step]
}
```

## Results

``` js
{
    'project-id': "55158a82a64a921c65cf9558",
    data: [ /* What you want */ ]
}