To expand all comments on a github pull request you can create a bookmark with the following code:

```
javascript:Array.from(document.getElementsByClassName('outdated-comment')).forEach(l => l.setAttribute('open',true));
```

Click the bookmark while in a pull request to expand all the outdated comments.  

Thanks to [Brendan Annable](https://coderwall.com/BrendanAnnable/comments#comments) via [coderwall.com](https://coderwall.com/p/akdgoq/expand-all-outdated-diff-comments-in-a-github-pull-request), and [Lauren Brandstein](https://github.com/laurenbrandstein) for an [updated version](https://gist.github.com/peterflynn/5980273#gistcomment-1443286).