Virtualizer
===========

Use ``Virtualizer`` to show a long list without creating a Form for every
record. Give it a scrollable element and the row heights. It tells you which
rows to show as the user scrolls.

Record browser with a RepeatingPanel
------------------------------------

Create an HTML Form called ``Demo`` with an HTML Form called ``RecordRow``
nested inside it. Open ``Demo`` to see
10,000 records and a button that jumps to record 5,001. The RepeatingPanel
receives just the nearby records. Two spacers reserve room for the rows
above and below them, so the row Forms can lay out normally.

Demo HTML
~~~~~~~~~

.. code-block:: html

   <section>
     <h1>Record browser</h1>
     <anvil-component type="Button" name="jump" prop:text="Jump to record 5,001"></anvil-component>
     <anvil-component type="Label" name="status"></anvil-component>
     <div anvil:dom-node="scroll_area" tabindex="0" role="region"
          aria-label="Records" style="height: 320px; overflow: auto; overflow-anchor: none;">
       <div anvil:dom-node="before" aria-hidden="true"></div>
       <anvil-component type="RepeatingPanel" name="rows"
                        prop:item_template="Demo.RecordRow"
                        prop:spacing_above="none" prop:spacing_below="none"></anvil-component>
       <div anvil:dom-node="after" aria-hidden="true"></div>
     </div>
   </section>

Demo Python
~~~~~~~~~~~

.. code-block:: python

   from anvil import handle
   from anvil_extras.virtualize import Virtualizer

   from ._anvil_designer import DemoTemplate

   ROW_HEIGHT = 40


   class Demo(DemoTemplate):
       def __init__(self, **properties):
           self.init_components(**properties)
           self.records = [
               {"label": f"Record {i:,}"} for i in range(1, 10_001)
           ]
           self.visible_indexes = None
           self.virtualizer = Virtualizer(
               count=len(self.records),
               component=self,
               scroll_element=self.dom_nodes["scroll_area"],
               estimate_size=lambda index: ROW_HEIGHT,
               on_change=self.update_visible_rows,
           )

       @handle("jump", "click")
       def jump_to_record(self, **event_args):
           self.virtualizer.scroll_to_index(5_000, align="start")

       def update_visible_rows(self):
           items = list(self.virtualizer.get_virtual_items())
           total_height = self.virtualizer.get_total_size()
           before = items[0].start if items else 0
           end = items[-1].end if items else 0

           self.dom_nodes["before"].style.height = f"{before}px"
           self.dom_nodes["after"].style.height = f"{total_height - end}px"
           indexes = [item.index for item in items]
           # Avoid rebuilding the same row Forms for every pixel of scrolling.
           if indexes != self.visible_indexes:
               self.rows.items = [self.records[index] for index in indexes]
               self.visible_indexes = indexes
           self.status.text = (
               f"{len(items)} row Forms mounted / {len(self.records):,} records"
           )

RecordRow HTML
~~~~~~~~~~~~~~

.. code-block:: html

   <div style="height: 40px; display: flex; align-items: center; padding-inline: 12px;">
     <anvil-component type="Label" bind:text="self.item['label']"
                      prop:spacing_above="none" prop:spacing_below="none"></anvil-component>
   </div>

RecordRow Python
~~~~~~~~~~~~~~~~

.. code-block:: python

   from ._anvil_designer import RecordRowTemplate


   class RecordRow(RecordRowTemplate):
       def __init__(self, **properties):
           self.init_components(**properties)

Activity feed with positioned row Forms
---------------------------------------

Create an HTML Form called ``ActivityFeed`` with an HTML Form called
``ActivityRow`` nested inside it. Open
``ActivityFeed`` to see a feed whose milestone entries are taller. One
container reserves the full scroll height. Add each row Form to that
named HTML component and position it at the offset returned by the
virtualizer. Forms that stay in view are reused as the list scrolls.

ActivityFeed HTML
~~~~~~~~~~~~~~~~~

.. code-block:: html

   <section>
     <h1>Activity feed</h1>
     <anvil-component type="Label" name="status"></anvil-component>
     <div anvil:dom-node="scroll_area" tabindex="0" role="region"
          aria-label="Activity" style="height: 320px; overflow: auto;">
       <div anvil:name="list_content" style="position: relative;"></div>
     </div>
   </section>

ActivityFeed Python
~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   from anvil_extras.virtualize import Virtualizer

   from .ActivityRow import ActivityRow
   from ._anvil_designer import ActivityFeedTemplate


   class ActivityFeed(ActivityFeedTemplate):
       def __init__(self, **properties):
           self.init_components(**properties)
           self.entries = [
               {
                   "title": f"Entry {i:,}",
                   "detail": "Milestone reached" if i % 5 == 0 else "",
               }
               for i in range(1, 10_001)
           ]
           self.visible_rows = {}
           self.virtualizer = Virtualizer(
               count=len(self.entries),
               component=self,
               scroll_element=self.dom_nodes["scroll_area"],
               estimate_size=self.entry_height,
               on_change=self.update_visible_rows,
           )

       def entry_height(self, index):
           return 68 if self.entries[index]["detail"] else 40

       def update_visible_rows(self):
           items = list(self.virtualizer.get_virtual_items())
           list_height = self.virtualizer.get_total_size()
           # Reserve space for every entry, including rows that are off-screen.
           self.list_content.style["height"] = f"{list_height}px"

           # Keep the Forms the virtualizer still needs, including rows just
           # outside the viewport. Detach the rest to keep the list small.
           needed_indexes = {item.index for item in items}
           indexes_to_remove = self.visible_rows.keys() - needed_indexes
           for index in indexes_to_remove:
               row = self.visible_rows.pop(index)
               row.remove_from_parent()

           for item in items:
               index = item.index
               if index not in self.visible_rows:
                   row = ActivityRow(item=self.entries[index])
                   node = row.dom_nodes["entry"]
                   node.style.top = f"{item.start}px"
                   node.style.height = f"{item.size}px"
                   # Keep the Forms in entry order when scrolling backwards.
                   position = sum(existing < index for existing in self.visible_rows)
                   self.list_content.add_component(row, index=position)
                   self.visible_rows[index] = row

           self.status.text = (
               f"{len(items)} row Forms mounted / {len(self.entries):,} entries"
           )

ActivityRow HTML
~~~~~~~~~~~~~~~~

.. code-block:: html

   <div anvil:dom-node="entry"
        style="position: absolute; inset-inline: 0; box-sizing: border-box; padding-inline: 12px;">
     <anvil-component type="Label" bind:text="self.item['title']"
                      prop:spacing_above="none" prop:spacing_below="none"></anvil-component>
     <anvil-component type="Label" bind:text="self.item['detail']"
                      bind:visible="bool(self.item['detail'])"
                      prop:spacing_above="none" prop:spacing_below="none"></anvil-component>
   </div>

ActivityRow Python
~~~~~~~~~~~~~~~~~~

.. code-block:: python

   from ._anvil_designer import ActivityRowTemplate


   class ActivityRow(ActivityRowTemplate):
       def __init__(self, **properties):
           self.init_components(**properties)

Choosing a layout
-----------------

* Use a RepeatingPanel if you already have a row template and want rows
  to follow one another in normal layout. Keep each row's actual height
  in step with ``estimate_size``.
* Position row Forms if you want each row's placement to follow its
  returned offset directly, or if you need to keep overlapping rows
  mounted from one scroll position to the next. In the activity feed,
  ``estimate_size`` returns the known height for each entry.

How it works
------------

* ``component`` is the Form that owns the list. The helper starts and
  cleans up its observers when that Form enters and leaves the page.
  Once the scroll area has a visible size, it calls ``on_change`` without
  arguments. A separate ``show`` handler is unnecessary for these examples.
* ``get_virtual_items()`` returns the rows to display, including a few
  just outside the visible area. Each item has a zero-based ``index``
  into your records, a ``start`` and ``end`` offset, and a ``size``,
  all in pixels except the index.
* Call ``scroll_to_index(index, align="start")`` while the list is visible
  to bring a row to the top, even if its Form does not exist yet. The
  default, ``align="auto"``, scrolls only as far as needed.
* After appending records, call ``update(count=len(records))`` and render
  the nearby rows again. Neither Python list changes nor item edits are
  observed automatically. In the RepeatingPanel example, also set
  ``visible_indexes = None`` when replacing existing records.
* For fixed-height rows, the positioned example keeps Forms by index. When replacing or reordering
  entries, call ``self.list_content.clear()`` and
  ``self.visible_rows.clear()`` before updating the count and rendering.
  Otherwise a mounted Form would still show its previous ``item``. Supplying
  ``get_item_key`` gives the virtualizer stable record identities; your own
  rendering code must also update or replace its Forms. Keep the height at
  each index unchanged: this wrapper does not expose remeasurement after
  changing a row's height. The variable-height example uses heights known
  when the list is created.
* Keep edits on the records so they survive when row Forms are recreated.
* These examples supply known row heights. ``estimate_size`` does not
  measure a Form's rendered content. Keep CSS heights and estimates in
  agreement, including padding and borders.

Loading data separately
-----------------------

Rendering fewer Forms and fetching fewer records are separate choices.
``Virtualizer`` needs the number of records it can display. For an infinite
feed, use the number **already loaded**, not the length of a server search.
This keeps the scrollbar within the records available in the client.

For a Data Tables search, retain one iterator and consume the next batch.
Do not call ``list(search)`` or ``len(search)`` to initialise the list, and
avoid repeatedly slicing from the start of the search.

.. code-block:: python

   # Run in a load-button handler. The server returns a client-readable search.
   self.cursor = iter(anvil.server.call("search_records"))
   self.entries = []
   self.has_more = True

   # Run when the user asks for more, or approaches the last loaded row.
   batch = []
   for _ in range(100):
       try:
           batch.append(next(self.cursor))
       except StopIteration:
           self.has_more = False
           break
   self.entries.extend(batch)
   self.virtualizer.update(count=len(self.entries))
   self.update_visible_rows()

In a real handler, guard against starting a second request while the first
is loading, and disable the load button once ``has_more`` is false. A
``next()`` call may fetch another database page and suspend. If loading
fails partway through a batch, reload a fresh search rather than retrying
the partially consumed cursor and silently skipping those records.

To load automatically, check the final index from ``get_virtual_items()``
in your rendering callback. For example,
``items[-1].index >= len(self.entries) - 2`` requests the next batch near
the loaded end. Check that ``items`` is non-empty and respect the same
loading and exhaustion guards. The helper has no separate data-loading event.

A server query's ``q.page_size(100)`` controls database transfer size.
The loop above controls how many records become available to the list.
They can use different sizes. An exact final batch may need one more
request to discover that the iterator is exhausted.

API summary
-----------

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Argument or method
     - Purpose
   * - ``count``
     - Number of available records; does not fetch or count them for you.
   * - ``component``
     - Owning Form or component; controls observer mounting and cleanup.
   * - ``scroll_element``
     - The scrollable DOM element, such as ``self.dom_nodes["scroll_area"]``.
   * - ``estimate_size(index)``
     - Row height in pixels for a zero-based record index.
   * - ``on_change()``
     - Render the nearby rows when scrolling or sizing changes.
   * - ``get_item_key(index)``
     - Optional stable key for each record; defaults to its index.
   * - ``get_virtual_items()``
     - Nearby indexes and their pixel offsets, including a small overscan.
   * - ``get_total_size()``
     - Total height to reserve for the available records.
   * - ``update(count=...)``
     - Set the available record count after loading or changing records.
   * - ``scroll_to_index(index, align="auto")``
     - Scroll to a zero-based index. Alignment is ``auto``, ``start``, ``center`` or ``end``.

For a dropdown that renders its options directly, see the
`MultiSelectDropDown render method <https://github.com/anvilistas/anvil-extras/blob/7a3e625c5d2983323442edb321f3380bd24e8504/client_code/MultiSelectDropDown/DropDown/__init__.py#L430-L451>`_.
