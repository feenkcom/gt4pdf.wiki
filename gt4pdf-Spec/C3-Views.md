Every model object must be inspectable in detail. Rules for all views:
- list items open (spawn) the model object they show;
- views never fail on null objects: they show an empty or explanatory view instead;
- **when an object should show a view of another object, use a `forward` view**. This is the only allowed way: never duplicate the
  other object's view code, and never call the other object's view method directly (e.g. `^(range gtSourceFor: aView) priority: 20` is
  not allowed) — a direct call loses the information that one view was created from another object's view. `forward` views are filled
  asynchronously and cost about 1 s each in the view tester; that is acceptable because views are tested selectively (§C4.3);
- every view declares the question it answers with `question:` (`GtPhlowView>>question:`): one short, concrete question about the
  inspected object, e.g. `question: 'Which objects does this PDF contain?'`; agents read it to know what the view is for. A `forward`
  view states the question its target view answers for this object. `question:` answers the question, not the view: in a cascade,
  send it right after `title:`, and a view built by a helper is `^(… ) question: '…'; yourself`;
- each part's document lists the views every class must have; add more only if useful.

