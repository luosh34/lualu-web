cd lualu-web

# 创建 README.md 文件，内容如下：
cat > README.md << 'EOF'
# 卤阿卤网页版

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/luosh34/lualu-web)

## 一键部署
点击上方按钮，用 GitHub 登录 Vercel 即可自动部署
EOF

# 然后提交
git add README.md
git commit -m "add deploy button"
git push origin main
