This page details common tt-installer issues and their solutions.

# Software versions are empty or "null"
If you see an error like this:
<img width="867" height="280" alt="image" src="https://github.com/user-attachments/assets/2d48f0d6-486b-4302-b5ce-2ebdc132ce63" />
You have likely been rate limited by the GitHub API, which only allows 60 unauthenticated requests per hour. To resolve this, you can provide a github token to the script to authenticate your request:
```bash
./install.sh --github-token="your_token_here"
```
To create a fine-grained PAT for your GitHub account, visit [this page](https://github.com/settings/personal-access-tokens). The token requires no permissions beyond read access to public repositories. tt-installer uses the token _only_ for fetching software versions.

 If you're unsure how to use tt-installer with arguments, visit [Getting Started](https://github.com/tenstorrent/tt-installer/wiki/Customizing-your-installation#getting-started).