Focus
#####

Use this endpoint to manipulate and obtain details on Mautic's Focus Items.

.. vale off

Permissions
***********

.. vale on

The Focus Items API uses the ``focus:items`` permission set. Each endpoint requires the permission listed in its section. An ``own`` permission applies to Focus Items that the User created, and an ``other`` permission applies to Focus Items that other Users created.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``focus:items:viewown``
     - View your own Focus Items
   * - ``focus:items:viewother``
     - View Focus Items that other Users created
   * - ``focus:items:editown``
     - Edit your own Focus Items
   * - ``focus:items:editother``
     - Edit Focus Items that other Users created
   * - ``focus:items:create``
     - Create new Focus Items
   * - ``focus:items:deleteown``
     - Delete your own Focus Items
   * - ``focus:items:deleteother``
     - Delete Focus Items that other Users created
   * - ``focus:items:publishown``
     - Change the publication status and dates of your own Focus Items
   * - ``focus:items:publishother``
     - Change the publication status and dates of Focus Items that other Users created
   * - ``focus:items:full``
     - Full access to all Focus Item operations

Using the Mautic API library
****************************

.. vale off

You can interact with this API using the :xref:`Mautic API Library` as below, or the various HTTP endpoints described in this document.

.. vale on

.. code-block:: php

   <?php
   use Mautic\MauticApi;
   use Mautic\Auth\ApiAuth;

   // ...
   $initAuth = new ApiAuth();
   $auth     = $initAuth->newAuth($settings);
   $apiUrl   = "https://example.com";
   $api      = new MauticApi();
   $focusApi = $api->newApi("focus", $auth, $apiUrl);

.. vale off

Get Focus Item
**************

.. vale on

Retrieves an individual Focus Item.

.. code-block:: php

   <?php

   //...
   $focus = $focusApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /focus/ID``

**Required permission:** ``focus:items:viewown`` for your own Focus Items, or ``focus:items:viewother`` for Focus Items that other Users created.

.. _get Focus Item response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Focus Item.
* Returns ``404 Not Found`` when the Focus Item ID doesn't exist.

.. code-block:: json

   {
       "focus": {
           "isPublished": true,
           "dateAdded": "2026-11-20T10:15:32+00:00",
           "dateModified": "2026-11-21T08:42:10+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 4,
           "name": "Spring sale bar",
           "category": {
               "createdByUser": "Admin Mautic",
               "modifiedByUser": null,
               "id": 2,
               "title": "Promotions",
               "alias": "promotions",
               "description": null,
               "color": null,
               "bundle": "plugin:focus"
           },
           "description": "Announces the spring sale on every page",
           "type": "link",
           "website": "https://example.com",
           "style": "bar",
           "publishUp": null,
           "publishDown": null,
           "properties": {
               "bar": {
                   "allow_hide": 1,
                   "push_page": 1,
                   "sticky": 1,
                   "size": "large",
                   "placement": "top"
               },
               "animate": 1,
               "link_activation": 1,
               "colors": {
                   "primary": "27184e",
                   "text": "ffffff",
                   "button": "fdb933",
                   "button_text": "27184e"
               },
               "content": {
                   "headline": "Spring sale - 20% off everything",
                   "tagline": "Ends Sunday",
                   "link_text": "Shop now",
                   "link_url": "https://example.com/sale",
                   "link_new_window": 1,
                   "font": "Arial, Helvetica, sans-serif",
                   "css": null
               },
               "when": "immediately",
               "timeout": null,
               "frequency": "everypage",
               "stop_after_conversion": 1,
               "stop_after_close": 0
           },
           "utmTags": {
               "utmSource": "mautic",
               "utmMedium": "focus",
               "utmCampaign": "spring-sale",
               "utmContent": null
           },
           "form": null,
           "htmlMode": "basic",
           "html": null,
           "editor": null,
           "cache": null,
           "projects": []
       }
   }

.. _get Focus Item properties:

Focus Item properties
---------------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - Focus Item publication status
   * - ``dateAdded``
     - datetime
     - Focus Item record creation date and time
   * - ``dateModified``
     - datetime/null
     - Focus Item record last modification date and time
   * - ``createdBy``
     - integer
     - ID of the User who created the Focus Item
   * - ``createdByUser``
     - string
     - Name of the User who created the Focus Item
   * - ``modifiedBy``
     - integer/null
     - ID of the User who last modified the Focus Item
   * - ``modifiedByUser``
     - string/null
     - Name of the User who last modified the Focus Item
   * - ``id``
     - integer
     - ID of the Focus Item
   * - ``name``
     - string
     - Name of the Focus Item
   * - ``category``
     - object/null
     - Category of the Focus Item, with its ``id``, ``title``, ``alias``, ``description``, ``color``, and ``bundle``. ``null`` when the Focus Item has no Category
   * - ``description``
     - string/null
     - Description of the Focus Item
   * - ``type``
     - string
     - Goal of the Focus Item - ``form`` collects data with a Form, ``link`` sends visitors to a URL, and ``notice`` displays a message
   * - ``website``
     - string/null
     - URL of the website that Mautic uses to show a preview of the Focus Item in the builder
   * - ``style``
     - string
     - How the Focus Item displays on the website - ``bar``, ``modal``, ``notification``, or ``page``
   * - ``publishUp``
     - datetime/null
     - Date and time when the Focus Item's publication starts
   * - ``publishDown``
     - datetime/null
     - Date and time when the Focus Item's publication ends
   * - ``properties``
     - object
     - Display, color, content, and engagement settings. Refer to :ref:`Display properties <Focus Item display properties>` for its keys
   * - ``utmTags``
     - object/array
     - UTM tags that Mautic adds to tracked links - ``utmSource``, ``utmMedium``, ``utmCampaign``, and ``utmContent``. An empty array ``[]`` when no request has set UTM tags
   * - ``form``
     - integer/null
     - ID of the Form that the Focus Item displays when ``type`` is ``form``
   * - ``htmlMode``
     - string/null
     - Content mode - ``basic`` builds the content from the ``properties.content`` settings, ``editor`` uses ``editor``, and ``html`` uses ``html``. Mautic uses ``basic`` when the value is ``null``
   * - ``html``
     - string/null
     - Custom HTML content of the Focus Item, used when ``htmlMode`` is ``html``
   * - ``editor``
     - string/null
     - Content of the Focus Item from the editor, used when ``htmlMode`` is ``editor``
   * - ``cache``
     - string/null
     - **Read-only.** Mautic doesn't set this property, so the value is ``null``
   * - ``projects``
     - array
     - Projects that the Focus Item belongs to

.. vale off

List Focus Items
****************

.. vale on

Retrieves a list of Focus Items.

.. code-block:: php

   <?php

   //...
   $focusItems = $focusApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /focus``

**Required permission:** ``focus:items:viewown``. Without ``focus:items:viewother``, the list contains only the Focus Items that you created.

Query parameters
----------------

.. list-table::
   :widths: 20 20 60
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``search``
     - string
     - String or search command to filter Focus Items, such as ``is:published`` or ``category:promotions``
   * - ``start``
     - integer
     - Starting row for the returned Focus Items - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Focus Items to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Column to sort by. Any column in the response is valid.

       **Note**: convert ``camelCase`` properties to ``snake_case``. For example, ``dateAdded`` becomes ``date_added``, ``publishUp`` becomes ``publish_up``, and so on
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only Focus Items whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns only ``id``, ``name``, and ``category`` from the Focus Item properties, along with the publication and audit properties

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Focus Items list.

.. code-block:: json

   {
       "total": 1,
       "focus": [
           {
               "isPublished": true,
               "dateAdded": "2026-11-20T10:15:32+00:00",
               "dateModified": "2026-11-21T08:42:10+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 4,
               "name": "Spring sale bar",
               "category": null,
               "description": "Announces the spring sale on every page",
               "type": "link",
               "website": "https://example.com",
               "style": "bar",
               "publishUp": null,
               "publishDown": null,
               "properties": {
                   "bar": {
                       "allow_hide": 1,
                       "push_page": 1,
                       "sticky": 1,
                       "size": "large",
                       "placement": "top"
                   },
                   "animate": 1,
                   "colors": {
                       "primary": "27184e"
                   },
                   "content": {
                       "headline": "Spring sale - 20% off everything",
                       "link_text": "Shop now",
                       "link_url": "https://example.com/sale",
                       "font": "Arial, Helvetica, sans-serif"
                   },
                   "when": "immediately",
                   "frequency": "everypage"
               },
               "utmTags": [],
               "form": null,
               "htmlMode": "basic",
               "html": null,
               "editor": null,
               "cache": null,
               "projects": []
           }
       ]
   }

Properties
----------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``total``
     - integer
     - Total count of Focus Items
   * - ``focus``
     - array
     - List of Focus Items

For the other properties, refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Create Focus Item
*****************

.. vale on

Creates a new Focus Item.

.. code-block:: php

   <?php

   $data = [
       'name'       => 'Spring sale bar', // Required
       'type'       => 'link',            // Required
       'style'      => 'bar',             // Required
       'website'    => 'https://example.com',
       'html_mode'  => 'basic',
       'properties' => [
           'bar' => [
               'allow_hide' => 1,
               'sticky'     => 1,
               'size'       => 'large',
               'placement'  => 'top',
           ],
           'colors' => [
               'primary' => '27184e',
           ],
           'content' => [
               'headline'  => 'Spring sale - 20% off everything',
               'link_text' => 'Shop now',
               'link_url'  => 'https://example.com/sale',
               'font'      => 'Arial, Helvetica, sans-serif',
           ],
           'when'      => 'immediately',
           'frequency' => 'everypage',
       ],
   ];

   $focus = $focusApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /focus/new``

**Required permission:** ``focus:items:create``. To set ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``focus:items:publishown``. Without it, Mautic sets ``isPublished`` to ``false`` and ignores ``publishUp`` and ``publishDown``.

.. _create Focus Item POST parameters:

POST parameters
---------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``name``
     - string
     - **Required.**

       Name of the Focus Item
   * - ``type``
     - string
     - **Required.**

       Goal of the Focus Item - ``form``, ``link``, or ``notice``
   * - ``style``
     - string
     - **Required.**

       How the Focus Item displays on the website - ``bar``, ``modal``, ``notification``, or ``page``
   * - ``description``
     - string
     - Description of the Focus Item
   * - ``website``
     - string
     - URL of the website that Mautic uses to show a preview of the Focus Item in the builder
   * - ``html_mode``
     - string
     - Content mode - ``basic``, ``editor``, or ``html``. The response returns this value as ``htmlMode``
   * - ``editor``
     - string
     - Content of the Focus Item when ``html_mode`` is ``editor``
   * - ``html``
     - string
     - Custom HTML content of the Focus Item when ``html_mode`` is ``html``
   * - ``category``
     - integer
     - ID of the Category to assign to the Focus Item
   * - ``projects``
     - array
     - IDs of the Projects to assign to the Focus Item
   * - ``isPublished``
     - boolean
     - Publication status of the Focus Item
   * - ``publishUp``
     - datetime
     - Date and time when the Focus Item's publication starts
   * - ``publishDown``
     - datetime
     - Date and time when the Focus Item's publication ends
   * - ``properties``
     - object
     - Display, color, content, and engagement settings. Refer to the :ref:`Display properties <Focus Item display properties>` table for available options
   * - ``utmTags``
     - object
     - UTM tags to add to tracked links, with the keys ``utmSource``, ``utmMedium``, ``utmCampaign``, and ``utmContent``
   * - ``form``
     - integer
     - ID of the Form to display when ``type`` is ``form``

.. _Focus Item display properties:

Display properties
~~~~~~~~~~~~~~~~~~

These parameters reside within the ``properties`` object. Settings that turn a behavior on or off take ``1`` for yes or ``0`` for no.

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``bar``
     - object
     - Settings for the ``bar`` style:

       * ``allow_hide``: lets the visitor hide the bar
       * ``push_page``: pushes the website content down instead of overlapping it
       * ``sticky``: keeps the bar visible while the visitor scrolls
       * ``size``: ``large`` or ``regular``
       * ``placement``: ``top`` or ``bottom``
   * - ``modal``
     - object
     - Settings for the ``modal`` style. ``placement`` accepts ``top``, ``middle``, or ``bottom``
   * - ``notification``
     - object
     - Settings for the ``notification`` style. ``placement`` accepts ``top_left``, ``top_right``, ``bottom_left``, or ``bottom_right``
   * - ``animate``
     - integer
     - Animates the Focus Item when it appears
   * - ``link_activation``
     - integer
     - Displays the Focus Item when the visitor clicks a link on the website, if ``when`` is ``leave``
   * - ``colors``
     - object
     - Hex color codes without the ``#``, in the keys ``primary``, ``text``, ``button``, and ``button_text``
   * - ``content``
     - object
     - Content for the ``basic`` content mode, in the keys ``headline``, ``tagline``, ``link_text``, ``link_url``, ``link_new_window``, ``font``, and ``css``. For the ``link`` type, Mautic tracks clicks on ``link_url``
   * - ``when``
     - string
     - When the Focus Item engages the visitor - ``immediately``, ``scroll_slight``, ``scroll_middle``, ``scroll_bottom``, or ``leave``
   * - ``timeout``
     - string
     - Delay in seconds before the Focus Item engages the visitor
   * - ``frequency``
     - string
     - How often the Focus Item engages the visitor - ``everypage``, ``once``, ``q2min``, ``q15min``, ``hourly``, or ``daily``
   * - ``stop_after_conversion``
     - integer
     - Stops showing the Focus Item to a visitor after they submit the Form or click the link
   * - ``stop_after_close``
     - integer
     - Stops showing the Focus Item to a visitor after they close it

Response
========

* Returns ``201 Created`` when the request successfully creates a Focus Item.

The response is a JSON object similar to :ref:`Get Focus Item <get Focus Item response>`.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Create batch Focus Items
************************

.. vale on

Creates multiple Focus Items in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'  => 'Spring sale bar',
           'type'  => 'notice',
           'style' => 'bar',
       ],
       [
           'name'  => 'Newsletter sign-up',
           'type'  => 'form',
           'style' => 'modal',
           'form'  => 3,
       ],
   ];

   $focusItems = $focusApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /focus/batch/new``

**Required permission:** ``focus:items:create``. To update an existing Focus Item by including its ``id``, the request also requires ``focus:items:editown`` or ``focus:items:editother``, depending on who created the Focus Item.

POST parameters
---------------

Pass an array of Focus Item objects. Each Focus Item object accepts the same parameters as those described in :ref:`Create Focus Item <create Focus Item POST parameters>`.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Focus Item, in the order of the request.
* Each status code is ``201`` for a created Focus Item, or ``200`` for an existing Focus Item that the request updated.

The response contains a ``focus`` array of Focus Item objects similar to :ref:`Get Focus Item <get Focus Item response>` and a ``statusCodes`` array. When any Focus Item in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

.. _edit Focus Item:

Edit Focus Item
***************

.. vale on

Edits a Focus Item.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Focus Item if the ID is missing. The new Focus Item gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Fields you leave out of the request reset - for example, ``description`` becomes ``null``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data. The request fails when the Focus Item ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 4;
   $data = [
       'name'        => 'Spring sale bar',
       'description' => 'Announces the extended spring sale',
   ];

   // Create a new Focus Item if ID 4 isn't found
   $createIfNotFound = true;

   $focus = $focusApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /focus/ID/edit``: updates an existing Focus Item or creates a new one when the ID doesn't exist.
* ``PATCH /focus/ID/edit``: updates an existing Focus Item. The request fails when the ID doesn't exist.

**Required permission:** ``focus:items:editown`` for your own Focus Items, or ``focus:items:editother`` for Focus Items that other Users created. When ``PUT`` creates a new Focus Item, the request requires ``focus:items:create`` and ``focus:items:editother``. To change ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``focus:items:publishown`` or ``focus:items:publishother``. Without it, Mautic keeps the current values.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Focus Item <create Focus Item POST parameters>`. All parameters are optional for ``PATCH``. A ``PUT`` request must include ``name``, ``type``, and ``style``.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Focus Item or ``201 Created`` when the request creates a Focus Item.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Focus Item or ``404 Not Found`` error when the Focus Item ID doesn't exist.

The response is a JSON object similar to :ref:`Get Focus Item <get Focus Item response>`.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Edit batch Focus Items
**********************

.. vale on

Edits multiple Focus Items in a single request. Like :ref:`Edit Focus Item <edit Focus Item>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'          => 4,
           'description' => 'Announces the extended spring sale',
       ],
       [
           'id'   => 5,
           'form' => 7,
       ],
   ];

   // Set to true to create new Focus Items for IDs that aren't found
   $createIfNotFound = false;

   $focusItems = $focusApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /focus/batch/edit``: updates existing Focus Items or creates new ones when an ID doesn't exist.
* ``PATCH /focus/batch/edit``: updates existing Focus Items. The request fails for each ID that doesn't exist.

**Required permission:** same as :ref:`Edit Focus Item <edit Focus Item>`, for each Focus Item in the request.

POST parameters
---------------

Pass an array of Focus Item objects. Each Focus Item object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Focus Item <edit Focus Item>`.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Focus Item, in the order of the request.
* Each status code is ``200`` for an updated Focus Item or ``201`` for a Focus Item that ``PUT`` created.
* A ``403`` status code means you don't have permission to edit that Focus Item, and ``404`` means ``PATCH`` didn't find the ID.

The response contains a ``focus`` array of Focus Item objects similar to :ref:`Get Focus Item <get Focus Item response>` and a ``statusCodes`` array. When any Focus Item in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Delete Focus Item
*****************

.. vale on

Deletes a Focus Item.

.. code-block:: php

   <?php

   $focus = $focusApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /focus/ID/delete``

**Required permission:** ``focus:items:deleteown`` for your own Focus Items, or ``focus:items:deleteother`` for Focus Items that other Users created.

Response
========

* Returns ``200 OK`` when the request successfully deletes the Focus Item.
* Returns ``404 Not Found`` when the Focus Item ID doesn't exist.

The response is a JSON object containing the data of the deleted Focus Item, similar to :ref:`Get Focus Item <get Focus Item response>`.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Delete batch Focus Items
************************

.. vale on

Deletes multiple Focus Items in a single request.

.. code-block:: php

   <?php

   $ids        = [4, 5];
   $focusItems = $focusApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /focus/batch/delete?ids=4,5``

**Required permission:** ``focus:items:deleteown`` or ``focus:items:deleteother``, depending on who created each Focus Item.

Query parameters
----------------

.. list-table::
   :widths: 20 20 60
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``ids``
     - string
     - **Required.**

       Comma-separated list of the IDs of the Focus Items to delete

Response
========

* Returns ``200 OK`` when the request completes.

The response contains a ``focus`` array with the data of the deleted Focus Items, similar to :ref:`Get Focus Item <get Focus Item response>`. When the request can't delete a Focus Item, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Focus Item properties <get Focus Item properties>`.

.. vale off

Get Focus Item JavaScript
*************************

.. vale on

Retrieves the JavaScript that displays a Focus Item on a website. The public script URL, ``https://example.com/focus/ID.js``, returns the script only while the Focus Item's publication status and dates make it visible. This endpoint returns the script whatever the publication status.

The Mautic API library has no dedicated method for this endpoint, so call ``makeRequest`` on the Focus Item context.

.. code-block:: php

   <?php

   //...
   $response   = $focusApi->makeRequest("focus/$id/js", [], 'POST');
   $javascript = $response['js'];

.. vale off

HTTP request
============

.. vale on

``POST /focus/ID/js``

This endpoint doesn't require a Focus Item permission.

Response
========

* Returns ``200 OK`` when the request successfully generates the JavaScript.
* Fails when the Focus Item ID doesn't exist.

.. code-block:: json

   {
       "js": "(function(window){...})(window);"
   }

Properties
----------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``js``
     - string
     - Minified JavaScript that renders the Focus Item on the website
