コンフリクトを避けるために,デフォルトブランチを作業前に最新にすることを心がけましょう  
`git checkout dev`  
`git pull origin dev`  
この際、ローカルの変更があると怒られる場合があります
その時は`git stash`で一時退避させましょう

`git checkout your_branch`  
`git merge dev`
