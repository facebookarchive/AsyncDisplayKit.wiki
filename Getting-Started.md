## Quick Start

1. Create an `ASDisplayNode` subclass. [Why?](#why)
2. Import the header: `#import <AsyncDisplayKit/ASDisplayNode+Subclasses.h>`
	* Clarification: Like `UIGestureRecognizer`, a distinction is made between clients of `ASDisplayNode` and subclasses. This header file is for subclasses, whereas `AsyncDisplayKit/ASDisplayNode.h` is for clients.
3. Use `ASImageNode` for images, and `ASTextNode` for non-editable text to take advantage of their background decoding and rendering (in addition to the usual asynchronous sizing).
4. For other dynamically-sized content, implement `-calculateSizeThatFits:` and return the intended size of the node. This value will be cached, and may be invalidated with a call to `-invalidateCalculatedSize`.
	* __DO__: expect this method to be called on a background queue.
	* __DO__: cache expensive intermediate results, as needed, in this method.
	* __DO__: take responsibility for the your descendant nodes, and call their `-sizeToFit:` methods from within `-calculateSizeThatFits:`.
	* __DO NOT__: forget to call `[super calculateSizeThatFits:]`.
5. Add UIViews or otherwise main-thread-affined functionality in `-didLoad`.
	* __DO NOT__: forget to call `[super didLoad]`.
6. Implement layout in your node's `-layout` method.
	* This method is called from the main thread, as the overhead of relative positioning is trivial relative to content-sizing (as noted in the conceptual primer).
	* Nodes may have both subnodes as well as `UIView` or `CALayer` children, hence the main thread affinity

## Tips

* <a name="why"></a>In order to take full advantage of AsyncDisplayKit, convert entire subtrees of your view hierarchy from `UIView` and `CALayer` subclasses to `ASDisplayNode` subclasses. __Don't interleave views and nodes — that'll break full recursive async layout__. 
	* In strict terms, the hierarchy may only ever degrade from node to view, node to layer, or view to layer, and never in the other direction.
	* Using views and layers as leaves in the node hierarchy is acceptable.
	* Setting the layer-backing flag on nodes when event handling is not needed is *strongly* preferred to hosting deep or complex non-node hierarchies within a node. Degrading to a deep, hand-maintained hierarchy loses interface consistency, some performance benefits, and the ability to easily modify the code to return to view backing if needed later.
* __Look for parallelization wins__. For example, each story in Paper's story strip is a node. Since the subnodes in each story node are tied together, the amount of layout and sizing that can be done in parallel is limited, and improving parallelization requires reasoning about that dependency graph. However, individual story nodes are completely independent and all have identical layout constraints — either they're all screen-sized, or they're all mini-story-sized — and that means the story strip can trivially be parallelized.
* Remember, a frame is 16.67ms long (one frame at 60fps = 1s / 60 = 16.67ms). Realistically, your main-thread budget is probably a bit more than half of that, owing to event handling and application overhead. __Break up or background-process your heavyweight operations as much as possible__!
* __Consider taking advantage of AsyncDisplayKit's other optimizations, if the tradeoffs are appropriate__. For example, subtree precompositing breaks touch handling for individual subnodes and does not (yet) provide `UIAccessibilityContainer` support, but lets you replace entire subtrees of your view hierarchy with a single static image.

## Additional Notes

* `ASTextNode` is a asynchronously-sized text container resembling a `UILabel` or non-editable `UITextView`.
* `ASImageNode` is a croppable background-decoded image view. As a subclass of `ASControlNode`, it supports button-like behavior, using a target pattern similar to `UIControl`.
* AsyncDisplayKit does not break significantly from the pattern of recursive layout in UIKit; __background sizing of a single hierarchy is not automatically highly parallel__. Unburdening the main thread for expensive sizing, however, is *extremely* significant and valuable for performance.
* __AsyncDisplayKit really shines in table and collection views__. The ability to allocate and lay out complex hierarchies off the main thread unlocks a great deal of potential concurrency. However, `UITableView` and `UICollectionView` initialize/dequeue and configure reusable views on-demand, very near to the point at which the cells are needed for immediate display in their visible area. This doesn't work so well for an architecture which enables background processing, where ahead-of-time preparation can and does reduce the absolute amount of time from hierarchy creation and configuration (as in, init/layout) to display. Nadine Salter explains in a [Paper Engineering Community thread](https://www.facebook.com/groups/551597518288687/593600997421672/):

> It turns out that integrating AsyncDisplayKit with UICollectionView or UITableView is a bit tricky. -tableView:cellForRowAtIndexPath: synchronously initialises / dequeues and configures a UITableViewCell at the very last minute — if you use nodes, they won't have time to complete their async layout and rendering until after the cell is already onscreen.
> 
> The solution is to move cell layout and rendering from synchronous lazy-loading to asynchronous pre-loading. Paper's story strip (which is not a UICollectionView, though the same principle applies) maintains a "working range" of stories that are likely to be displayed in the near future; as stories enter this working range, Paper adds them to an asynchronous rendering queue, and they're usually ready to go by the time you swipe to them. (Scott Goodson's NSLondon talk explains this in much more detail.)
> 
> We're working on a UITableView wrapper that provides a node-based, working range-powered API. The same technique will be generalisable to UICollectionView, though we're starting with the simpler version for AsyncDisplayKit's public launch. We'll post in the group once we have something for y'all to play with.

* `ASRangeController` and node-aware `UITableView` and `UICollectionView` implementations using it are currently planned, but not yet implemented.

* Nadine continues (in the [Paper Engineering Community thread](https://www.facebook.com/groups/551597518288687/593600997421672/)):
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
> 

---
With thanks to Nadine Salter ([@secretiverhyme](https://github.com/secretiverhyme)), David Walsh ([@borndangerous](https://github.com/borndangerous)), and Andrew Toulouse ([@toulouse](https://github.com/toulouse)) for their contributions.