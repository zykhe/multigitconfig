# Multi Git Config

A flexible system for managing multiple Git configurations across different contexts, allowing you to seamlessly switch between different user identities, SSH keys, and Git settings based on the repository you're working with.

## Why Use This System?

Managing multiple Git identities can be challenging, especially when you work across:
- Personal and professional projects
- Different organizations with different email addresses
- Projects requiring different SSH keys
- Different machines (Mac, Linux, Windows)

This system solves these problems by:
- Automatically applying the correct configuration based on repository location
- Supporting both absolute and relative paths for cross-platform compatibility
- Allowing you to maintain separate identities without manual configuration switching
- Providing a clean, organized structure for managing multiple Git contexts

## How It Works

The system uses Git's conditional includes feature to automatically load different configuration files based on the repository path. The main `.gitconfig` file acts as a router that includes the appropriate configuration based on where your repositories are located.

## File Structure

```
multigitconfig/
├── .gitconfig              # Main configuration file (routes to other configs)
├── .gitconfig-something    # Configuration for "something" context
├── .gitconfig-whatever     # Configuration for "whatever" context
└── README.md               # This file
```

## Setup Instructions

### 1. Copy the Configuration Files

Copy the configuration files to your home directory:

```bash
# Copy all config files to your home directory
cp multigitconfig/.gitconfig* ~/
```

### 2. Customize Your Configurations

Edit each configuration file to match your needs:

#### Main `.gitconfig`:
- Update the paths in the `[include]` sections to match your actual username and paths
- Add or remove `[includeIf]` sections for each context you need

#### Context-specific configs (`.gitconfig-something`, `.gitconfig-whatever`, etc.):
- Update the `[user]` section with your name and email for that context
- Update the `[core]` section with the appropriate SSH command for that context

### 3. Create Additional Contexts (Optional)

To add a new context:

1. Create a new configuration file (e.g., `.gitconfig-work`):

```ini
[user]
    email = your.work.email@company.com
    name = Your Professional Name
[core]
    sshCommand = "ssh -i ~/.ssh/work_ed25519"
```

2. Add an include directive to your main `.gitconfig`:

```ini
[includeIf "gitdir:~/work/**"]
    path = ~/.gitconfig-work
```

## Configuration Examples

### Personal Projects
```ini
[includeIf "gitdir:~/personal/**"]
    path = ~/.gitconfig-personal
```

### Work Projects
```ini
[includeIf "gitdir:~/work/**"]
    path = ~/.gitconfig-work
```

### Client Projects
```ini
[includeIf "gitdir:~/clients/**"]
    path = ~/.gitconfig-client
```

### Specific Repository
```ini
[includeIf "gitdir:~/special-project/"]
    path = ~/.gitconfig-special
```

## Cross-Platform Compatibility

The configuration supports both Mac and Linux systems:

- For Mac: Uses `~/` for home directory paths
- For Linux: Uses absolute paths like `/home/YOUR_USER/`
- The example configuration includes both styles for reference

## Verification

To verify your configuration is working:

1. Check your current Git configuration:
```bash
git config --list --show-origin
```

2. Navigate to different repositories and verify the correct configuration is applied:
```bash
cd ~/personal/some-repo
git config user.email
git config user.name

cd ~/work/another-repo
git config user.email
git config user.name
```

## Troubleshooting

### Configuration Not Applied
- Verify the paths in your `.gitconfig` match your actual repository locations
- Check that the configuration files exist in your home directory
- Use `git config --list --show-origin` to see which configuration files are being loaded

### SSH Key Issues
- Ensure the SSH keys specified in your configurations exist
- Test SSH connections manually: `ssh -T git@github.com`
- Add SSH keys to your SSH agent: `ssh-add ~/.ssh/your_key`

### Path Issues
- Use absolute paths for more reliable behavior
- Test paths with `ls` to ensure they're correct
- Remember that Git uses glob patterns, so `~/work/**` matches all subdirectories

## Advanced Usage

### Conditional Configuration Based on Remote URL
You can also configure based on the remote URL:

```ini
[includeIf "hasconfig:remote.*.url:git@github.com:work-org/**"]
    path = ~/.gitconfig-work
```

### Environment-Specific Settings
Add environment-specific settings in your context configs:

```ini
[commit]
    template = ~/.gitmessage-work
[pull]
    rebase = true
[push]
    default = simple
```

## Contributing

Feel free to submit issues, enhancement requests, or pull requests to improve this configuration system.

## License

This project is open source and available under the [MIT License](LICENSE).