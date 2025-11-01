[Blowfish](https://themes.gohugo.io/themes/blowfish/)

```bash
git init
git submodule add -b main https://github.com/nunocoracao/blowfish.git themes/blowfish
# Para actualizar los submodulos
git submodule update --remote --merge 
```

```bash
hugo server --disableFastRender --noHTTPCache
```