# Initial setup

1. Create a new repository on GitHub for master project (this project, jnmgb).
2. Create a new repository on GitHub for the node portion of master project (jnmg).
3. Create a new repository on GitHub for the Blazor WASM portion of master project (jnmgb-wasm).
4. Clone the master repository locally.
```
git clone https://githib.com/estimpson/jnmgb
```
5. In local repository, create new Nest API.
```
cd jnmgb
nest new api
```
> Note that `nest new` creates target as a git repository.
6. Set the remote for `api` to GitHub repository for the node portion (jnmg).
```
cd api
git remote add origin https://github.com/estimpson/jnmg.git
git branch -M main
git push -u origin main
git add -A
git commit -m "nest new"
git push
```
7. Add submodule `api` to the master repository.
```
cd ..\
git submodule add https://github.com/estimpson/jnmg api
git commit -m "nest new api"
git push
```
8. Create Blazor WAMS client.
```
mkdir client
cd client
dotnet new blazorwasm
dotnet new gitignore
```
9. Set the remote for `client` to GitHub repository for the client portion (jnmgb-wasm).
```
git remote add origin https://github.com/estimpson/jnmgb-wasm.git
git branch -M main
git push -u origin main
git add -A
git commit -m "dotnet new blazorwasm"
git push
```
10. Add submodule `client` to the master repository.
```
cd ..\
git submodule add https://github.com/estimpson/jnmgb-wasm client
git commit -m "dotnet new blazorwasm"
git push
```