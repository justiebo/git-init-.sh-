# git-init-.sh-
git init .sh
#!/bin/bash
USERNAME="твой-github-username"  # Замени!
for i in {1..15}; do
  gh repo create boost-project-$i --public --source=. --remote=origin --push --include-all
  echo "# Boost Project $i - 2025" > README.md
  git add README.md
  git commit -m "Initial commit: Crypto boost $i"
  git push origin main
  rm README.md  # Чистим для следующего
done
echo "Готово! +15 репо. Теперь у тебя 26+."
