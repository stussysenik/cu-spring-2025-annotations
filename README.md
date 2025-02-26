# Git Knowledge Base

This repository contains helpful learnings and best practices for working with Git, particularly focusing on SSH, submodules, and PDF handling.

## 🔑 SSH Configuration

### Setting Up SSH Keys
1. Generate a new SSH key:
   ```bash
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```
2. Add the key to ssh-agent:
   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_ed25519
   ```
3. Add the public key to your GitHub account settings

### Common SSH Issues & Solutions
| Issue | Solution |
|-------|----------|
| **Permission denied errors** | Ensure your SSH key is added to ssh-agent and GitHub |
| **Authentication failed** | Verify the correct key is being used with `ssh -vT git@github.com` |
| **Multiple GitHub accounts** | Use SSH config file to manage different identities |

Example SSH config for multiple accounts:
```
# ~/.ssh/config
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
```

## 📦 Git Submodules

### Basic Submodule Commands
```bash
# Add a submodule
git submodule add <repository-url> <path>

# Initialize submodules after cloning
git submodule init
git submodule update

# Update all submodules to their latest commits
git submodule update --remote
```

### Best Practices
- Always initialize submodules after cloning: `git clone --recurse-submodules`
- Keep submodules on specific commits/tags rather than branches
- Update submodules deliberately and test after updates

## 📄 Managing PDFs in Git

### Best Practices
1. **Consider necessity**: Only commit PDFs that are:
   - Essential documentation
   - Cannot be generated from source
   - Unlikely to change frequently

2. **Use Git LFS** for large PDFs:
   ```bash
   git lfs install
   git lfs track "*.pdf"
   git add .gitattributes
   ```

3. **Alternatives to committing PDFs**:
   - Store in release assets
   - Use external document management systems
   - Generate PDFs from source files (e.g., LaTeX, Markdown)

### PDF Storage Considerations
- ⚠️ PDFs increase repository size permanently
- ⚠️ Binary files don't diff well
- ✅ Consider using Git LFS for repositories with many PDFs
- ✅ Document PDF update procedures in project guidelines

## 📚 Additional Resources
- [GitHub's SSH Guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
- [Git Submodule Documentation](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [Git LFS Documentation](https://git-lfs.github.com/)
