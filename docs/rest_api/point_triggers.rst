.. vale off

Point Triggers
##############

.. vale on

Use this endpoint to manipulate and obtain details on Mautic's Point Triggers. A Point Trigger runs its events when a Contact reaches a set number of Points. For example, an event can send an Email or modify the Contact's Tags.

.. vale off

Permissions
***********

.. vale on

The Point Triggers API uses the ``point:triggers`` permission set. Each endpoint requires the permission listed in its section.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Permission
     - Description
   * - ``point:triggers:view``
     - View Point Triggers
   * - ``point:triggers:create``
     - Create new Point Triggers
   * - ``point:triggers:edit``
     - Edit Point Triggers
   * - ``point:triggers:delete``
     - Delete Point Triggers
   * - ``point:triggers:publish``
     - Set the activation status and activation dates of Point Triggers
   * - ``point:triggers:full``
     - Full access to all Point Trigger operations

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
   $triggerApi = $api->newApi("pointTriggers", $auth, $apiUrl);

.. vale off

Get Point Trigger
*****************

.. vale on

Retrieves an individual Point Trigger.

.. code-block:: php

   <?php

   //...
   $trigger = $triggerApi->get($id);

.. vale off

HTTP request
============

.. vale on

``GET /points/triggers/ID``

**Required permission:** ``point:triggers:view``

.. _get Point Trigger response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Point Trigger.
* Returns ``404 Not Found`` when the Point Trigger ID doesn't exist.

.. code-block:: json

   {
       "trigger": {
           "isPublished": true,
           "dateAdded": "2026-11-18T09:12:45+00:00",
           "dateModified": "2026-11-18T09:20:03+00:00",
           "createdBy": 1,
           "createdByUser": "Admin Mautic",
           "modifiedBy": 1,
           "modifiedByUser": "Admin Mautic",
           "id": 1,
           "name": "Sales-ready Contacts",
           "category": {
               "createdByUser": "Admin Mautic",
               "modifiedByUser": null,
               "id": 4,
               "title": "Sales scoring",
               "alias": "sales-scoring",
               "description": null,
               "color": null,
               "bundle": "point"
           },
           "description": "Runs when a Contact reaches 100 Points",
           "publishUp": null,
           "publishDown": null,
           "points": 100,
           "color": "4e5d9d",
           "events": {
               "1": {
                   "id": 1,
                   "name": "Tag as sales-ready",
                   "description": null,
                   "type": "lead.changetags",
                   "order": 1,
                   "properties": {
                       "add_tags": [
                           "sales-ready"
                       ],
                       "remove_tags": []
                   }
               },
               "2": {
                   "id": 2,
                   "name": "Send sales introduction",
                   "description": null,
                   "type": "email.send",
                   "order": 2,
                   "properties": {
                       "email": 3
                   }
               }
           },
           "triggerExistingLeads": false,
           "projects": []
       }
   }

.. _get Point Trigger properties:

.. vale off

Point Trigger properties
------------------------

.. vale on

.. vale off

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``isPublished``
     - boolean
     - Point Trigger activation status
   * - ``dateAdded``
     - datetime
     - Point Trigger record creation date and time
   * - ``dateModified``
     - datetime/null
     - Point Trigger record last modification date and time
   * - ``createdBy``
     - integer
     - ID of the User who created the Point Trigger
   * - ``createdByUser``
     - string
     - Name of the User who created the Point Trigger
   * - ``modifiedBy``
     - integer/null
     - ID of the User who last modified the Point Trigger
   * - ``modifiedByUser``
     - string/null
     - Name of the User who last modified the Point Trigger
   * - ``id``
     - integer
     - **Read-only.** ID of the Point Trigger
   * - ``name``
     - string
     - Name of the Point Trigger
   * - ``category``
     - object/null
     - The Category assigned to the Point Trigger
   * - ``description``
     - string/null
     - Description of the Point Trigger
   * - ``publishUp``
     - datetime/null
     - Activation date and time for the Point Trigger
   * - ``publishDown``
     - datetime/null
     - Deactivation date and time for the Point Trigger
   * - ``points``
     - integer
     - Minimum number of Points a Contact needs before the Point Trigger runs its events
   * - ``color``
     - string
     - Hex color code, without the ``#`` sign, that marks Contacts who have at least the ``points`` value
   * - ``events``
     - object
     - Events that the Point Trigger runs. Each key is an event ID, and each value is an event object described in :ref:`Point Trigger event properties <get Point Trigger event properties>`
   * - ``triggerExistingLeads``
     - boolean
     - Whether saving an active Point Trigger also runs its events for existing Contacts that already have at least the ``points`` value
   * - ``projects``
     - array
     - Projects assigned to the Point Trigger

.. vale on

.. _get Point Trigger event properties:

.. vale off

Point Trigger event properties
------------------------------

.. vale on

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``id``
     - integer
     - **Read-only.** ID of the event
   * - ``name``
     - string
     - Name of the event
   * - ``description``
     - string/null
     - Description of the event
   * - ``type``
     - string
     - Event type, such as ``email.send`` or ``lead.changetags``. Refer to :ref:`Get Point Trigger event types <get Point Trigger event types>` for the available types
   * - ``order``
     - integer
     - **Read-only.** Position of the event in the Point Trigger, starting at ``1``
   * - ``properties``
     - object
     - Settings for the event type, such as the Email ID for ``email.send``

.. vale off

List Point Triggers
*******************

.. vale on

Retrieves a list of Point Triggers.

.. code-block:: php

   <?php

   //...
   $triggers = $triggerApi->getList($searchFilter, $start, $limit, $orderBy, $orderByDir, $publishedOnly, $minimal);

.. vale off

HTTP request
============

.. vale on

``GET /points/triggers``

**Required permission:** ``point:triggers:view``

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
     - String or search command to filter Point Triggers, such as ``is:published`` or ``ids:1,2``. A plain string matches the name and description
   * - ``start``
     - integer
     - Starting row for the returned Point Triggers - defaults to 0
   * - ``limit``
     - integer
     - Maximum number of Point Triggers to return - defaults to the list limit set in Mautic's Configuration
   * - ``orderBy``
     - string
     - Property to sort by, such as ``name`` or ``points``
   * - ``orderByDir``
     - string
     - Order direction - ``asc`` or ``desc``. Defaults to ``asc``
   * - ``published``
     - boolean
     - Returns only Point Triggers whose ``isPublished`` value is ``true``
   * - ``minimal``
     - boolean
     - Returns each Point Trigger without the ``publishUp``, ``publishDown``, ``points``, ``color``, ``events``, ``triggerExistingLeads``, and ``projects`` properties

Response
========

* Returns ``200 OK`` when the request successfully retrieves the Point Triggers list.

.. code-block:: json

   {
       "total": 1,
       "triggers": [
           {
               "isPublished": true,
               "dateAdded": "2026-11-19T14:02:11+00:00",
               "dateModified": null,
               "createdBy": 1,
               "createdByUser": "Admin Mautic",
               "modifiedBy": null,
               "modifiedByUser": null,
               "id": 3,
               "name": "Engaged Contacts",
               "category": null,
               "description": null,
               "publishUp": null,
               "publishDown": null,
               "points": 50,
               "color": "a0acb8",
               "events": {
                   "4": {
                       "id": 4,
                       "name": "Send product tips",
                       "description": null,
                       "type": "email.send",
                       "order": 1,
                       "properties": {
                           "email": 6
                       }
                   }
               },
               "triggerExistingLeads": false,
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
     - Total count of Point Triggers
   * - ``triggers``
     - array
     - List of Point Triggers

For the other properties, refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Create Point Trigger
********************

.. vale on

Creates a new Point Trigger.

.. code-block:: php

   <?php

   $data = [
       'name'                 => 'Sales-ready Contacts', // Required
       'description'          => 'Runs when a Contact reaches 100 Points',
       'points'               => 100,
       'color'                => '4e5d9d',
       'triggerExistingLeads' => false,
       'events'               => [
           [
               'name'       => 'Tag as sales-ready', // Required
               'type'       => 'lead.changetags',    // Required
               'properties' => [
                   'add_tags'    => ['sales-ready'],
                   'remove_tags' => [],
               ],
           ],
           [
               'name'       => 'Send sales introduction',
               'type'       => 'email.send',
               'properties' => [
                   'email' => 3,
               ],
           ],
       ],
   ];

   $trigger = $triggerApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /points/triggers/new``

**Required permission:** ``point:triggers:create``. To create an active Point Trigger or set its activation dates, the request also requires ``point:triggers:publish``. Without it, Mautic creates the Point Trigger as inactive and ignores ``publishUp`` and ``publishDown``.

.. _create Point Trigger POST parameters:

POST parameters
---------------

.. vale off

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``name``
     - string
     - **Required.**

       Name of the Point Trigger
   * - ``description``
     - string
     - Description of the Point Trigger
   * - ``category``
     - integer
     - ID of the Category to assign to the Point Trigger
   * - ``points``
     - integer
     - Minimum number of Points a Contact needs before the Point Trigger runs its events. Defaults to ``0``
   * - ``group``
     - integer
     - ID of the Point Group whose score the Point Trigger evaluates. When you don't set it, the Point Trigger evaluates the Contact's total Points. The response doesn't include this property
   * - ``color``
     - string
     - Hex color code, without the ``#`` sign, that marks Contacts who have at least the ``points`` value. Defaults to ``a0acb8``
   * - ``triggerExistingLeads``
     - boolean
     - Set to ``true`` to run the events for existing Contacts that already have at least the ``points`` value when you save an active Point Trigger. Mautic runs each event once per Contact. Defaults to ``false``
   * - ``isPublished``
     - boolean
     - Point Trigger activation status. Defaults to ``true`` when the User has the ``point:triggers:publish`` permission
   * - ``publishUp``
     - datetime
     - Activation date and time for the Point Trigger
   * - ``publishDown``
     - datetime
     - Deactivation date and time for the Point Trigger
   * - ``projects``
     - array
     - IDs of the Projects to assign to the Point Trigger. Mautic ignores this parameter unless the User has the ``project:project:associate`` permission
   * - ``events``
     - array
     - Events for the Point Trigger to run. Refer to the :ref:`Point Trigger event parameters <Point Trigger event parameters>` table for available options

.. vale on

.. _Point Trigger event parameters:

.. vale off

Point Trigger event parameters
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. vale on

These parameters reside within each item of the ``events`` array. Mautic sets each event's ``order`` from its position in the array, so it ignores an ``order`` value in the request.

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``name``
     - string
     - **Required.**

       Name of the event
   * - ``type``
     - string
     - **Required.**

       Event type, such as ``email.send``. Refer to :ref:`Get Point Trigger event types <get Point Trigger event types>` for the available types
   * - ``description``
     - string
     - Description of the event
   * - ``properties``
     - object
     - Settings for the event type, such as ``{"email": 3}`` for ``email.send``, or ``add_tags`` and ``remove_tags`` lists of Tag names for ``lead.changetags``. Mautic saves the value as sent, without validating it against the event type

.. _create Point Trigger response:

Response
========

* Returns ``201 Created`` when the request successfully creates a Point Trigger.

The response is a JSON object similar to :ref:`Get Point Trigger <get Point Trigger response>`. In this response, the keys of the ``events`` object are temporary keys that start with ``new``, not event IDs. Use the ``id`` of each event instead.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Create batch Point Triggers
***************************

.. vale on

Creates multiple Point Triggers in a single request.

.. code-block:: php

   <?php

   $data = [
       [
           'name'   => 'Sales-ready Contacts',
           'points' => 100,
       ],
       [
           'name'   => 'Engaged Contacts',
           'points' => 50,
       ],
   ];

   $triggers = $triggerApi->createBatch($data);

.. vale off

HTTP request
============

.. vale on

``POST /points/triggers/batch/new``

**Required permission:** ``point:triggers:create``. The ``point:triggers:publish`` requirement from :ref:`Create Point Trigger <create Point Trigger POST parameters>` also applies.

POST parameters
---------------

Pass an array of Point Trigger objects. Each Point Trigger object accepts the same parameters as those described in :ref:`Create Point Trigger <create Point Trigger POST parameters>`. Mautic creates a new Point Trigger for each object, even when the object includes an ``id``.

Response
========

* Returns ``201 Created`` when the request completes. The ``statusCodes`` array holds the result for each Point Trigger, in the order of the request.
* Each status code is ``201`` for a created Point Trigger.

The response contains a ``triggers`` array of Point Trigger objects similar to :ref:`Get Point Trigger <get Point Trigger response>` and a ``statusCodes`` array. When any Point Trigger in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

.. _edit Point Trigger:

Edit Point Trigger
******************

.. vale on

Edits a Point Trigger.

This operation supports ``PUT`` or ``PATCH`` depending on the desired behavior:

* ``PUT``: **full replacement**. The request creates a new Point Trigger if the ID is missing. The new Point Trigger gets the next available ID, not the ID in the URL. If the ID exists, the request clears all existing data and replaces it with the provided values. Fields you leave out of the request reset - for example, ``description`` becomes ``null``.
* ``PATCH``: **partial update**. The request only updates field values based on the request data, and keeps the events that the request leaves out. The request fails when the Point Trigger ID doesn't exist.

To update an existing event, include its ``id`` in the event object. Mautic adds each event object without an ``id`` as a new event.

.. code-block:: php

   <?php

   $id   = 1;
   $data = [
       'name'   => 'Sales-ready Contacts',
       'points' => 120,
       'events' => [
           [
               'id'         => 2, // Existing event
               'name'       => 'Send sales introduction',
               'type'       => 'email.send',
               'properties' => [
                   'email' => 5,
               ],
           ],
           [
               'name'       => 'Add to sales Segment', // New event
               'type'       => 'lead.changelists',
               'properties' => [
                   'addToLists'      => [7],
                   'removeFromLists' => [],
               ],
           ],
       ],
   ];

   // Create a new Point Trigger if ID 1 isn't found
   $createIfNotFound = true;

   $trigger = $triggerApi->edit($id, $data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /points/triggers/ID/edit``: updates an existing Point Trigger or creates a new one when the ID doesn't exist.
* ``PATCH /points/triggers/ID/edit``: updates an existing Point Trigger. The request fails when the ID doesn't exist.

**Required permission:** ``point:triggers:edit``. When ``PUT`` creates a new Point Trigger, the request also requires ``point:triggers:create``. To change ``isPublished``, ``publishUp``, or ``publishDown``, the request also requires ``point:triggers:publish``. Without it, Mautic removes those parameters from the request before saving.

POST parameters
---------------

Accepts the same parameters as those described in :ref:`Create Point Trigger <create Point Trigger POST parameters>`. All parameters are optional for ``PATCH``. Each event object also accepts an ``id`` to update that existing event.

Response
========

* ``PUT``: returns ``200 OK`` when the request successfully updates the Point Trigger or ``201 Created`` when the request creates a Point Trigger.
* ``PATCH``: returns ``200 OK`` when the request successfully updates the Point Trigger or ``404 Not Found`` error when the Point Trigger ID doesn't exist.

The response is a JSON object similar to :ref:`Get Point Trigger <get Point Trigger response>`. When the request adds events, the response uses temporary keys for them in the ``events`` object, as described in :ref:`Create Point Trigger <create Point Trigger response>`.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Edit batch Point Triggers
*************************

.. vale on

Edits multiple Point Triggers in a single request. Like :ref:`Edit Point Trigger <edit Point Trigger>`, this operation supports ``PUT`` or ``PATCH``.

.. code-block:: php

   <?php

   $data = [
       [
           'id'     => 1,
           'points' => 120,
       ],
       [
           'id'     => 3,
           'points' => 60,
       ],
   ];

   // Set to true to create new Point Triggers for IDs that aren't found
   $createIfNotFound = false;

   $triggers = $triggerApi->editBatch($data, $createIfNotFound);

.. vale off

HTTP request
============

.. vale on

* ``PUT /points/triggers/batch/edit``: updates existing Point Triggers or creates new ones when an ID doesn't exist.
* ``PATCH /points/triggers/batch/edit``: updates existing Point Triggers. The request fails for each ID that doesn't exist.

**Required permission:** ``point:triggers:edit``. When ``PUT`` creates a new Point Trigger, the request also requires ``point:triggers:create``. The ``point:triggers:publish`` requirement from :ref:`Edit Point Trigger <edit Point Trigger>` also applies.

POST parameters
---------------

Pass an array of Point Trigger objects. Each Point Trigger object requires an ``id`` and accepts the same parameters as those described in :ref:`Edit Point Trigger <edit Point Trigger>`.

Response
========

* Returns ``200 OK`` when the request completes. The ``statusCodes`` array holds the result for each Point Trigger, in the order of the request.
* Each status code is ``200`` for an updated Point Trigger, ``201`` for a Point Trigger that ``PUT`` created, or ``404`` for an ID that ``PATCH`` didn't find.

The response contains a ``triggers`` array of Point Trigger objects similar to :ref:`Get Point Trigger <get Point Trigger response>` and a ``statusCodes`` array. When any Point Trigger in the batch fails, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Delete Point Trigger
********************

.. vale on

Deletes a Point Trigger.

.. code-block:: php

   <?php

   $trigger = $triggerApi->delete($id);

.. vale off

HTTP request
============

.. vale on

``DELETE /points/triggers/ID/delete``

**Required permission:** ``point:triggers:delete``

Response
========

* Returns ``200 OK`` when the request successfully deletes the Point Trigger.
* Returns ``404 Not Found`` when the Point Trigger ID doesn't exist.

The response is a JSON object containing the data of the deleted Point Trigger, similar to :ref:`Get Point Trigger <get Point Trigger response>`. The ``id`` in the response is ``null`` because the Point Trigger no longer exists.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Delete batch Point Triggers
***************************

.. vale on

Deletes multiple Point Triggers in a single request.

.. code-block:: php

   <?php

   $ids      = [1, 3];
   $triggers = $triggerApi->deleteBatch($ids);

.. vale off

HTTP request
============

.. vale on

``DELETE /points/triggers/batch/delete?ids=1,3``

**Required permission:** ``point:triggers:delete``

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

       Comma-separated list of the IDs of the Point Triggers to delete

Response
========

* Returns ``200 OK`` when the request completes.

The response contains a ``triggers`` array with the data of the deleted Point Triggers, similar to :ref:`Get Point Trigger <get Point Trigger response>`. When the request can't delete a Point Trigger, the response also contains an ``errors`` object.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

Delete Point Trigger events
***************************

.. vale on

Requests the removal of specific events from a Point Trigger.

.. note::

   In Mautic 7.1, this endpoint removes the events from the Point Trigger it returns, but doesn't save the change. The events stay on the Point Trigger and appear again in the next request.

.. code-block:: php

   <?php

   $trigger = $triggerApi->deleteTriggerEvents($triggerId, [1, 2]);

.. vale off

HTTP request
============

.. vale on

``DELETE /points/triggers/ID/events/delete?events[]=1&events[]=2``

**Required permission:** ``point:triggers:edit``

Query parameters
----------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``events``
     - array
     - **Required.**

       Array of the IDs of the Point Trigger events to delete

Response
========

* Returns ``200 OK`` when Mautic processes the request.
* Returns ``400 Bad Request`` when ``events`` isn't an array.
* Returns ``404 Not Found`` when the Point Trigger ID doesn't exist.

The response is a JSON object containing the Point Trigger without the requested events, similar to :ref:`Get Point Trigger <get Point Trigger response>`.

Properties
----------

Refer to :ref:`Point Trigger properties <get Point Trigger properties>`.

.. vale off

.. _get Point Trigger event types:

Get Point Trigger event types
*****************************

.. vale on

Retrieves the event types that you can use in a Point Trigger. The list includes event types that installed Plugins add.

.. code-block:: php

   <?php

   $eventTypes = $triggerApi->getEventTypes();

.. vale off

HTTP request
============

.. vale on

``GET /points/triggers/events/types``

**Required permission:** ``point:triggers:view``

Response
========

* Returns ``200 OK`` when the request successfully retrieves the event types.

.. code-block:: json

   {
       "eventTypes": {
           "campaign.changecampaign": "Modify contact's campaigns",
           "lead.changelists": "Modify contact's segments",
           "lead.changetags": "Modify contact's tags",
           "plugin.leadpush": "Push contact to integration",
           "email.send": "Send an email",
           "email.send_to_user": "Send an email to user"
       }
   }

Properties
----------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``eventTypes``
     - object
     - Available event types. Each key is an event type to use in the ``type`` property of a Point Trigger event, and each value is the event type's label
