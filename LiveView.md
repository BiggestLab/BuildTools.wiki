1. Install ASDF: https://asdf-vm.com/guide/getting-started.html

2. Delete your current Erlang installation:
  * If you installed it with apt, do "sudo apt purge erlang*"
  * If you installed with kerl, open ~/.bashrc and comment out the line "source /opt/erlang/25.3.2.2/activate"

3. Install erlang in asdf with these command:
   ```
      asdf plugin add erlang https://github.com/asdf-vm/asdf-erlang.git
      asdf install erlang latest
   ```
