# Initial setup

1. Create a new repository on GitHub for master project (this project).
2. Create a new repository on GitHub for the node portion of master project (jnmg).
3. Clone the master repository locally.
```
git clone https://githib.com/estimpson/jnmgb
```
4. In local repository, create new Nest API.
```
cd jnmgb
nest new api
```
Note that `nest new` creates target as a git repository.
5. Set the remote for `api` to GitHub repository for the node portion (jnmg).
```
cd api
git remote add origin https://github.com/estimpson/jnmg.git
git branch -M main
git push -u origin main
git add -A
git commit -m "nest new"
git push
```
6. Add submodule `api` to the master repository
```
cd ..\
git submodule add https://github.com/estimpson/jnmg api
git commit -m "nest new api"
git push
