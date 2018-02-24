# OS
Mac Sierra 10.12.6

# Summary
1. install homebrew
2. install pyenv by homebrew
3. install anaconda by peen
4. create environment by anaconda
5. install MeCab
6. install Word2Vec
7. download Pre-learned Word2Vec Model (Shiroyagi)

 # 1. install homebrew
Command following script in terminal then start install.

`$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)" `

Check results.
Command following script in terminal. If install failed, return Warning.

`$ brew doctor`

Update home-brew.

`brew update`

# 2. install pyenv by homebrew
Command following script in terminal then start install.

`brew install pyenv`

Save path.
Command following script at home directory and make sure .bash_profile exists.

`ls -a`

If .bash_profile exists then Command following script.

`vi .bash_profile`

Command following script then you can edit .bash_profile.
`i`

Add following new path setting.

`export PATH="/usr/local/Cellar/.pyenv/shims:$PATH"`

`export PATH=${PYENV_ROOT}/bin:$PATH`

`eval "$(pyenv init -)"`

Push esc key to finish edit mode.

Push shift + zz key script then .bash_profile will save.

Command following script then path information will be reflected.

`source .bash_profile`