# 1️⃣ Proje dizinine git
cd ~/projects/osint-tool

# 2️⃣ Tüm değişiklikleri ekle ve commit et
git add .
git commit -m "Initial commit: OSINT tool"

# 3️⃣ Remote branch’i rebase ile çek (remote’da README veya başka commit varsa sorun çıkmasın)
git pull origin main --rebase

# Eğer çakışma olursa:
# - Git hangi dosyalarda olduğunu gösterir
# - Çakışmayı çöz → git add <dosya> → git rebase --continue

# 4️⃣ Değişiklikleri push et
git push -u origin main

# 5️⃣ Remote kontrol (opsiyonel)
git remote -v
