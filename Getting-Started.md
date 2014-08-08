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

[...]

> Yes, AsyncDisplayKit really starts to shine once you have fully-node-backed subtrees.
> 
> UIWindow is indeed a UIView subclass, and ASDK does not currently provide a means by which to async-ify your entire view hierarchy, so you'll always have stock UIKit components at the tree's root. The more expensive parts of the view hierarchy are typically branches / leaves, though: text layout / sizing and image decoding are expensive, and simply having large numbers of nested UIViews can cause lag.
> 
> You can absolutely take advantage of ASDK nodes as simple leaves — for example, a view controller could kick off ASTextNode initialisation / layout / rendering in the background at init-time, but use stock UIKit components elsewhere, and still block the main thread less. You could even use ASTextNode synchronously if you don't care about blocking the main thread (e.g., you don't use client-side animations) but you do want to take advantage of TextKit.
> 
> If you have a node-based hierarchy, however, you can…
> - offload more-complex layout code to the background — use multiple subnodes' sizes in deciding where to place them, for example
> - enable layer-backing on some nodes that don't require touch handling (CALayer is lighter than UIView, which calls recursive functions when added to a view hierarchy), and then switch back to view-backing with a single line if touch handling becomes needed in future
> - enable subtree precompositing to remove even those remaining CALayer costs, if appropriate
> - use runloop amortisation to create entire view hierarchies over multiple runloops, without ever blocking the main thread so long that animations / touch events might hiccup
> - do all of this in advance and in the background, so complex content is ready to go by the time the user scrolls to it
> 
> If your app uses classic server-side animations — +[UIView animateWithDuration:animations:] — then you may not find these optimisations necessary: static animations are executed by a high-priority iOS system process that isn't affected by your app's main thread, and things will generally execute smoothly.
> 
> If, however, your app uses physics-based animations — iOS 7's UIKit Dynamics, Facebook's Pop, or UIScrollView on *any* version of iOS — then it executes animation in-process (see Scott's NSLondon talk for the gory details) and *will* be affected by main thread stalls.
> 
> So, you really want to look for places where your app lags — places where views aren't instantly filled with content and ready for interaction, where animations stutter, where scrolling jitters — and start by optimising those specific areas. If you're doing something silly like blocking the main thread with networking and data processing code, start by rethinking your app's architecture! If your app is in good shape but UIKit on a single thread just isn't cutting it, then AsyncDisplayKit can help.

---
Started by [David Walsh](https://fb.com/davidwalsh) ([@borndangerous](https://github.com/borndangerous)). Feel free to drop me a note directly with any suggestions or reference links and I'll do my best to start organizing things here until something more official/detailed makes sense.