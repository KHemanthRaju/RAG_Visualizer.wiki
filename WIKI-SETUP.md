# GitHub Wiki Setup Instructions

## Step 1: Enable Wiki on GitHub

1. Go to your repository: https://github.com/KHemanthRaju/RAG_Visualizer
2. Click on **Settings** (top right of the repository page)
3. Scroll down to **Features** section
4. Check the box next to **Wikis** to enable it
5. Click **Save** or the changes will auto-save

## Step 2: Push Wiki Files

Once wikis are enabled, run these commands:

```bash
cd /Users/etloaner/hemanth/RAG_Visualizer_Wiki
git remote set-url origin https://github.com/KHemanthRaju/RAG_Visualizer.wiki.git
git push -u origin main
```

If you get an error about the branch name, try:

```bash
git push -u origin master
```

## Step 3: Verify

After pushing, visit:
https://github.com/KHemanthRaju/RAG_Visualizer/wiki

You should see all the wiki pages!

## Wiki Pages Created

- **Home.md** - Main overview page
- **Installation.md** - Setup instructions
- **User-Guide.md** - How to use the application
- **Architecture.md** - Technical architecture
- **API-Reference.md** - Complete API documentation
- **Features.md** - Feature list
- **Troubleshooting.md** - Common issues and solutions
- **Contributing.md** - Contribution guidelines

