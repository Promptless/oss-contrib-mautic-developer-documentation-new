Marketing Messages
##################

Use this endpoint to manipulate and obtain details on Mautic's Marketing Messages. A Marketing Message groups the content that Mautic sends through each Channel, such as an Email or a Text Message. Campaigns send a Marketing Message through its enabled Channels.

.. vale off

Permissions
***********

.. vale on

The Marketing Messages API uses the ``channel:messages`` permission set. Each endpoint requires the permissions listed in its section. Permissions that end in ``own`` apply to Marketing Messages that you created, and permissions that end in ``other`` apply to Marketing Messages that other Users created.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``channel:messages:viewown``
     - View your own Marketing Messages
   * - ``channel:messages:viewother``
     - View Marketing Messages that other Users created
   * - ``channel:messages:editown``
     - Edit your own Marketing Messages
   * - ``channel:messages:editother``
     - Edit Marketing Messages that other Users created
   * - ``channel:messages:create``
     - Create new Marketing Messages
   * - ``channel:messages:deleteown``
     - Delete your own Marketing Messages
   * - ``channel:messages:deleteother``
     - Delete Marketing Messages that other Users created
   * - ``channel:messages:publishown``
     - Set the publication status and dates of your own Marketing Messages
   * - ``channel:messages:publishother``
     - Set the publication status and dates of Marketing Messages that other Users created
   * - ``channel:messages:full``
     - Full access to all Marketing Message operations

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
   $initAuth   = new ApiAuth();
   $auth       = $initAuth->newAuth($settings);
   $apiUrl     = "https://example.com";
   $api        = new MauticApi();
   $messageApi = $api->newApi("messages", $auth, $apiUrl);

.. vale off

Get Marketing Message
*********************

.. vale on

Retrieves an individual Marketing Message.

.. code-block:: php

   <?php

   //...
   $message = $messageApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /messages/ID``

**Required permission:** ``channel:messages:viewown`` for a Marketing Message that you created, or ``channel:messages:viewother`` for a Marketing Message that another User created.

.. _get Marketing Message response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Marketing Message.

.. code-block:: json

   {
       "message": {
           "isPublished": true,
           "dateAdded": "2026-11-18T09:12:45+00:00",
           "dateModified": "2026-11-18T09:20:03+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 3,
           "name": "Spring sale",
           "description": "Spring sale announcement for all Channels",
           "publishUp": null,
           "publishDown": null,
           "channels": [
               {
                   "id": 5,
                   "channel": "email",
                   "channelId": 12,
                   "channelName": "Spring sale Email",
                   "isEnabled": true
               },
               {
                   "id": 6,
                   "channel": "sms",
                   "channelId": null,
                   "channelName": null,
                   "isEnabled": false
               }
           ],
           "category": {
               "createdByUser": "Admin Mautic",
               "modifiedByUser": null,
               "id": 2,
               "title": "Promotions",
               "alias": "promotions",
               "description": null,
               "color": null,
               "bundle": "messages"
           },
           "projects": []
       }
   }

.. _get Marketing Message properties:

.. vale off

Marketing Message properties
----------------------------

.. vale on

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - Marketing Message publication status
   * - ``dateAdded``
     - datetime
     - **Read-only.** Marketing Message record creation date and time
   * - ``dateModified``
     - datetime
     - **Read-only.** Marketing Message record last modification date and time
   * - ``createdBy``
     - integer
     - **Read-only.** ID of the User who created the Marketing Message
   * - ``createdByUser``
     - string
     - **Read-only.** Name of the User who created the Marketing Message
   * - ``modifiedBy``
     - integer
     - **Read-only.** ID of the User who last modified the Marketing Message
   * - ``modifiedByUser``
     - string
     - **Read-only.** Name of the User who last modified the Marketing Message
   * - ``id``
     - integer
     - **Read-only.** ID of the Marketing Message
   * - ``name``
     - string
     - Name of the Marketing Message
   * - ``description``
     - string/null
     - Description of the Marketing Message
   * - ``publishUp``
     - datetime/null
     - Activation date and time for the Marketing Message
   * - ``publishDown``
     - datetime/null
     - Deactivation date and time for the Marketing Message
   * - ``channels``
     - array
     - List of the Channels saved for the Marketing Message, including Channels whose ``isEnabled`` value is ``false``. Refer to :ref:`Marketing Message Channel properties <get Marketing Message Channel properties>` for details
   * - ``category``
     - object/null
     - The Category assigned to the Marketing Message
   * - ``projects``
     - array
     - List of the Projects assigned to the Marketing Message. Each Project object contains its ``id`` and ``name``

.. _get Marketing Message Channel properties:

.. vale off

Marketing Message Channel properties
------------------------------------

.. vale on

Each object in the ``channels`` array describes one Channel. The ``email`` Channel is always available. The ``sms``, ``notification``, ``mobile_notification``, and ``tweet`` Channels are available when the Integration or transport that sends them is active, and Plugins can add other Channels.

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``id``
     - integer
     - **Read-only.** ID of the Channel record for the Marketing Message
   * - ``channel``
     - string
     - Channel type, such as ``email`` or ``sms``
   * - ``channelId``
     - integer/null
     - ID of the item that Mautic sends through the Channel, such as the ID of an Email for the ``email`` Channel
   * - ``channelName``
     - string/null
     - **Read-only.** Name of the item that ``channelId`` refers to. ``null`` when ``channelId`` is ``null`` or doesn't match an item
   * - ``isEnabled``
     - boolean
     - Channel status - ``true`` if the Marketing Message sends through this Channel

.. vale off

List Marketing Messages
***********************

.. vale on

Retrieves a list of Marketing Messages.

.. code-block:: php

   <?php

   //...
   $messages = $messageApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /messages``

**Required permission:** ``channel:messages:viewown``. Without ``channel:messages:viewother``, the list only contains the Marketing Messages that you created.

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
     - String or search command to filter Marketing Messages, such as ``Spring`` to match names or ``is:published``
   * - ``start``
     - integer
     - Starting row for the returned Marketing Messages - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Marketing Messages to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Property to sort by, such as ``name`` or ``dateAdded``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``
   * - ``published``
     - boolean
     - Returns only Marketing Messages whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns Marketing Messages without the ``publishUp``, ``publishDown``, ``channels``, ``category``, and ``projects`` properties

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Marketing Messages list.

.. code-block:: json

   {
       "total": 1,
       "messages": [
           {
               "isPublished": true,
               "dateAdded": "2026-11-18T09:12:45+00:00",
               "dateModified": "2026-11-18T09:20:03+00:00",
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": 1,
               "modifiedByUser": "Admin Mautic",
               "id": 3,
               "name": "Spring sale",
               "description": "Spring sale announcement for all Channels",
               "publishUp": null,
               "publishDown": null,
               "channels": [
                   {
                       "id": 5,
                       "channel": "email",
                       "channelId": 12,
                       "channelName": "Spring sale Email",
                       "isEnabled": true
                   },
                   {
                       "id": 6,
                       "channel": "sms",
                       "channelId": null,
                       "channelName": null,
                       "isEnabled": false
                   }
               ],
               "category": null,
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
     - Total count of Marketing Messages
   * - ``messages``
     - array
     - List of Marketing Messages

For the other properties, refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

Create Marketing Message
************************

.. vale on

Creates a new Marketing Message.

.. code-block:: php

   <?php

   $data = [
       'name'        => 'Spring sale',               // Required
       'description' => 'Spring sale announcement for all Channels',
       'category'    => 2,
       'channels'    => [
           'email' => [
               'channelId' => 12,
               'isEnabled' => true,
           ],
           'sms' => [
               'channelId' => 4,
               'isEnabled' => true,
           ],
       ],
   ];

   $message = $messageApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /messages/new``

**Required permission:** ``channel:messages:create``. To set ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``channel:messages:publishown``. Without it, Mautic sets ``isPublished`` to ``false`` and ignores ``publishUp`` and ``publishDown``.

.. _create Marketing Message POST parameters:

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

       Name of the Marketing Message
   * - ``description``
     - string
     - Description of the Marketing Message
   * - ``isPublished``
     - boolean
     - Marketing Message publication status - defaults to ``true``
   * - ``publishUp``
     - datetime
     - Activation date and time for the Marketing Message
   * - ``publishDown``
     - datetime
     - Deactivation date and time for the Marketing Message
   * - ``category``
     - integer
     - ID of the Category to assign to the Marketing Message
   * - ``channels``
     - object
     - Channels for the Marketing Message. Each key is the type of an available Channel, such as ``email``, and each value is an object with these properties:

       * ``channelId``: the ID of the item to send through the Channel, such as an Email ID. Required when ``isEnabled`` is ``true``
       * ``isEnabled``: ``true`` to send the Marketing Message through the Channel, or ``false``. Include it for each Channel in the request

       Mautic sets ``isEnabled`` to ``false`` for each available Channel that the request leaves out.
   * - ``projects``
     - array
     - IDs of the Projects to assign to the Marketing Message. Requires the ``project:project:associate`` permission - without it, Mautic ignores this parameter

Response
========

* Returns ``201 Created`` when the request successfully creates a Marketing Message.
* Returns ``400 Bad Request`` when validation fails, for example when ``name`` is missing or an enabled Channel has no ``channelId``.

The response is a JSON object similar to :ref:`Get Marketing Message <get Marketing Message response>`.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

Create batch Marketing Messages
*******************************

.. vale on

Creates multiple Marketing Messages in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'     => 'Spring sale',
           'channels' => [
               'email' => ['channelId' => 12, 'isEnabled' => true],
           ],
       ],
       [
           'name'     => 'Summer sale',
           'channels' => [
               'email' => ['channelId' => 13, 'isEnabled' => true],
           ],
       ],
   ];

   $messages = $messageApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /messages/batch/new``

**Required permission:** ``channel:messages:create``, plus ``channel:messages:publishown`` to set ``isPublished``, ``publishUp``, or ``publishDown``.

POST parameters
---------------

Pass an array of Marketing Message objects. Each Marketing Message object accepts the same parameters as those described in :ref:`Create Marketing Message <create Marketing Message POST parameters>`. Mautic creates a new Marketing Message for each object, even when the object includes an ``id``.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Marketing Message, in the order of the request.
* Each status code is ``201`` for a created Marketing Message, or an error code such as ``400`` for a Marketing Message that fails validation.

The response contains a ``messages`` array of Marketing Message objects similar to :ref:`Get Marketing Message <get Marketing Message response>` and a ``statusCodes`` array. When any Marketing Message in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

.. _edit Marketing Message:

Edit Marketing Message
**********************

.. vale on

Edits a Marketing Message.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Marketing Message if the ID is missing. The new Marketing Message gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Fields you leave out of the request reset - for example, ``description`` becomes ``null``, and ``isEnabled`` becomes ``false`` for every Channel when the request has no ``channels``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data, and leaves the Channels unchanged when the request has no ``channels``. The request fails when the Marketing Message ID doesn't exist.

.. code-block:: php

   <?php

   $id   = 3;
   $data = [
       'name'     => 'Spring sale - final week',
       'channels' => [
           'email' => [
               'channelId' => 14,
               'isEnabled' => true,
           ],
       ],
   ];

   // Create a new Marketing Message if ID 3 isn't found
   $createIfNotFound = true;

   $message = $messageApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /messages/ID/edit``: updates an existing Marketing Message or creates a new one when the ID doesn't exist.
* ``PATCH /messages/ID/edit``: updates an existing Marketing Message. The request fails when the ID doesn't exist.

**Required permission:** ``channel:messages:editown`` for a Marketing Message that you created, or ``channel:messages:editother`` for a Marketing Message that another User created. When ``PUT`` creates a new Marketing Message, the request also requires ``channel:messages:create``. To change ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``channel:messages:publishown`` or ``channel:messages:publishother``, depending on who created the Marketing Message. Without it, Mautic ignores those parameters.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Marketing Message <create Marketing Message POST parameters>`. All parameters are optional for ``PATCH``.

.. note::

   When the request includes ``channels``, Mautic sets ``isEnabled`` to ``false`` for each available Channel that the request leaves out, for both ``PUT`` and ``PATCH``. To keep a Channel enabled, include it in ``channels`` with ``isEnabled`` set to ``true``.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Marketing Message or ``201 Created`` when the request creates a Marketing Message.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Marketing Message or ``404 Not Found`` error when the Marketing Message ID doesn't exist.

The response is a JSON object similar to :ref:`Get Marketing Message <get Marketing Message response>`.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

Edit batch Marketing Messages
*****************************

.. vale on

Edits multiple Marketing Messages in a single request. Like :ref:`Edit Marketing Message <edit Marketing Message>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'   => 3,
           'name' => 'Spring sale - final week',
       ],
       [
           'id'       => 4,
           'channels' => [
               'email' => ['channelId' => 15, 'isEnabled' => true],
           ],
       ],
   ];

   // Set to true to create new Marketing Messages for IDs that aren't found
   $createIfNotFound = false;

   $messages = $messageApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /messages/batch/edit``: updates existing Marketing Messages or creates new ones when an ID doesn't exist.
* ``PATCH /messages/batch/edit``: updates existing Marketing Messages. The request fails for each ID that doesn't exist.

**Required permission:** ``channel:messages:editown`` or ``channel:messages:editother``, depending on who created each Marketing Message. When ``PUT`` creates a new Marketing Message, the request also requires ``channel:messages:create``.

POST parameters
---------------

Pass an array of Marketing Message objects. Each Marketing Message object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Marketing Message <edit Marketing Message>`, including the behavior for ``channels``.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Marketing Message, in the order of the request.
* Each status code is ``200`` for an updated Marketing Message, ``201`` for a Marketing Message that ``PUT`` created, or ``404`` for an ID that ``PATCH`` didn't find.

The response contains a ``messages`` array of Marketing Message objects similar to :ref:`Get Marketing Message <get Marketing Message response>` and a ``statusCodes`` array. When any Marketing Message in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

Delete Marketing Message
************************

.. vale on

Deletes a Marketing Message.

.. code-block:: php

   <?php

   $message = $messageApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /messages/ID/delete``

**Required permission:** ``channel:messages:deleteown`` for a Marketing Message that you created, or ``channel:messages:deleteother`` for a Marketing Message that another User created.

Response
========

* Returns ``200 OK`` when the request successfully deletes the Marketing Message.

The response is a JSON object containing the data of the deleted Marketing Message, similar to :ref:`Get Marketing Message <get Marketing Message response>`. The ``id`` in the response is ``null`` because the Marketing Message no longer exists.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.

.. vale off

Delete batch Marketing Messages
*******************************

.. vale on

Deletes multiple Marketing Messages in a single request.

.. code-block:: php

   <?php

   $ids      = [3, 4];
   $messages = $messageApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /messages/batch/delete?ids=3,4``

**Required permission:** ``channel:messages:deleteown`` or ``channel:messages:deleteother``, depending on who created each Marketing Message.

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

       Comma-separated list of the IDs of the Marketing Messages to delete

Response
========

* Returns ``200 OK`` when the request completes.

The response contains a ``messages`` array with the data of the deleted Marketing Messages, similar to :ref:`Get Marketing Message <get Marketing Message response>`. When the request can't delete a Marketing Message, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Marketing Message properties <get Marketing Message properties>`.
