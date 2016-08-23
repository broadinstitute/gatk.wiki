To expand all comments on a github pull request you can create a bookmark with the following code:

```
javascript:Array.from(document.getElementsByClassName('outdated-diff-comment-container')).forEach(l => l.classList.add('open'));
```

Click the bookmark while in a pull request to expand all the outdated comments.  

Thanks to [Brendan Annable](https://coderwall.com/BrendanAnnable/comments#comments) via [coderwall.com](https://coderwall.com/p/akdgoq/expand-all-outdated-diff-comments-in-a-github-pull-request). 
