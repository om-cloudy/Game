# git steps to push
cd ~/snake-game
git init
git config --global user.name "Om Thorat"
git config --global user.email "YOUR-GITHUB-EMAIL"
vim .gitignore
   venv/
  __pycache__/
  *.pyc
  db.sqlite3
  .env
git add .
git status
git commit -m "Initial commit - Django Snake Game"
git branch -M main
git remote add origin https://github.com/om-cloudy/Game.git
git remote set-url origin https://github.com/om-cloudy/Game.git  :optional if url is alredy set
  
