This has been created simply as a placeholder where hopefully a few of us in the community can collaboratively outline a simple tutorial for some common use-case(s), such as building a typical UICollectionView that takes advantage of AsyncDisplayKit, etc.

Feel free to modify/change/move however you'd like.

# General Notes

The below notes are migrated from [Nadine Salter](https://fb.com/nadi)'s comments on this [Paper Engineering Community thread](https://www.facebook.com/groups/551597518288687/593600997421672/). Feel free to begin structuring/re-organising however makes sense.

> It turns out that integrating AsyncDisplayKit with UICollectionView or UITableView is a bit tricky. -tableView:cellForRowAtIndexPath: synchronously initialises / dequeues and configures a UITableViewCell at the very last minute — if you use nodes, they won't have time to complete their async layout and rendering until after the cell is already onscreen.
> 
> The solution is to move cell layout and rendering from synchronous lazy-loading to asynchronous pre-loading. Paper's story strip (which is not a UICollectionView, though the same principle applies) maintains a "working range" of stories that are likely to be displayed in the near future; as stories enter this working range, Paper adds them to an asynchronous rendering queue, and they're usually ready to go by the time you swipe to them. (Scott Goodson's NSLondon talk explains this in much more detail.)
> 
> We're working on a UITableView wrapper that provides a node-based, working range-powered API. The same technique will be generalisable to UICollectionView, though we're starting with the simpler version for AsyncDisplayKit's public launch. We'll post in the group once we have something for y'all to play with
> 
> Some off-the-cuff thoughts on using AsyncDisplayKit...
> 
> - ASDisplayNodes can be initialised and configured off the main thread, and ASTextNode / ASImageNode can be used as drop-in replacements for UIKit text and image views. So, you can dispatch_async() node creation and configuration and prevent expensive operations (eg, text sizing and layout) from clobbering your app's framerate.
> - In order to take full advantage of AsyncDisplayKit, convert entire subtrees of your view hierarchy from UIViews to ASDisplayNodes. Don't interleave views and nodes — that'll break full recursive async layout. UIViews and CALayers as leaves in node-based subtrees are fine.
> - Look for parallelisation wins. For example, each story in Paper's story strip is a node. Since the subnodes in each story node are tied together, the amount of layout and sizing that can be done in parallel is limited, and improving parallelisation requires reasoning about that dependency graph. However, individual story nodes are completely independent and all have identical layout constraints — either they're all screen-sized, or they're all mini-story-sized — and that means the story strip can trivially be parallelised. (This is something the UITableView wrapper I mentioned above can take advantage of.)
> - Consider taking advantage of AsyncDisplayKit's other optimisations, if the tradeoffs are appropriate. For example, subtree precompositing breaks touch handling for individual subnodes and does not (yet) provide UIAccessibilityContainer support, but lets you replace entire subtrees of your view hierarchy with a single static image.

---
Started by [David Walsh](https://fb.com/davidwalsh) ([@borndangerous](https://github.com/borndangerous)). Feel free to drop me a note directly with any suggestions or reference links and I'll do my best to start organizing things here until something more official/detailed makes sense.