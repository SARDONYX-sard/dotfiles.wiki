# Windows PowerShell Profile

- Delayed loading, in which nearly 90% of the code (except aliases) is loaded after startup, reduces startup time to less than 200 ms.

- Behavioral code is also delayed loading. 
  Visual mode starts Neovim.

- Rich and heavy shell design such as oh-my-posh is also handled by lazy loading (when using PowerShell Core). Therefore, it is a simple Shell design (PowerShell & PowerShell Core) at the beginning.

![2023-06-08 (1)](https://github.com/SARDONYX-sard/dotfiles/assets/68905624/0e700949-2812-43bf-98ac-88d5e1d72a90)

# The main drawbacks of this dotfiles

- The commit object is very large because I wrote it when I didn't have much knowledge of git repository management, and I included images in .git.