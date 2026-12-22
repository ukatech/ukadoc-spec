# currentghost.scope(ID).animation.num

**カテゴリ:** Property system

Animation IDs for the specified scope ID of the current ghost.<br />
On GET: A comma-separated list of currently running animation IDs. This reflects the state only at the moment of retrieval; the animations are not guaranteed to still be running after the result is received and processed.<br />
*\[SET enabled\]* On SET: Runs the specified animation IDs in addition to any already running. Animations with unspecified IDs are not stopped. Multiple IDs can be specified at once, separated by commas, with the same behavior as specifying multiple `\i[]` tags in succession.

**対応:** SSP 2.8.28
