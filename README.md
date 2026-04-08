# Initialize the local directory as a Git repository
git init

# Add your files
git add .

# Commit the changes
git commit -m "Initial commit for Claude project"

# Branching to main (GitHub's default)
git branch -M main

# Link your local repo to the one you're creating
git remote add origin https://github.com/Festfinance/claude.git

# Push the code
git push -u origin main
