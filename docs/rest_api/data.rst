Dashboard widget data
#####################

Use this endpoint to obtain the data behind Mautic's Dashboard widgets, such as charts of Form submissions or tables of the most read Emails.

.. vale off

Permissions
***********

.. vale on

The Dashboard widget data endpoints don't require a specific permission. ``GET /data`` lists every widget type, whatever permissions the authenticated User's Role grants.

For ``GET /data/TYPE``, the Role's permissions for the feature behind the widget control which data the widget returns. Most widgets limit their data when the Role doesn't grant the ``viewother`` permission for that feature, such as ``form:forms:viewother`` for Form widgets. These widgets then return only data about items that the User created or owns. The ``report`` widget returns data only for a Report that the User can view.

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
   $dataApi  = $api->newApi("data", $auth, $apiUrl);

.. vale off

List widget types
*****************

.. vale on

Retrieves the widget types that you can request data for.

.. code-block:: php

   <?php

   //...
   $types = $dataApi->getList();

.. vale off

HTTP request
============

.. vale on

``GET /data``

.. _list widget types response:

Response
========

* Returns ``200 OK`` when the request successfully retrieves the widget types.

.. code-block:: json

   {
       "success": 1,
       "types": {
           "Core Widgets": {
               "recent.activity": "Recent Activity"
           },
           "Contact Widgets": {
               "created.leads.in.time": "Created contacts in time",
               "anonymous.vs.identified.leads": "Anonymous vs identified contacts",
               "lead.lifetime": "Lifecycle",
               "map.of.leads": "Map",
               "top.lists": "Top segments",
               "segments.build.time": "Segments build time",
               "top.creators": "Top contact creators",
               "top.owners": "Top contact owners",
               "created.leads": "Created contacts"
           },
           "Page Widgets": {
               "page.hits.in.time": "Page visits in time",
               "unique.vs.returning.leads": "Unique vs returning visitors",
               "dwell.times": "Dwell times",
               "popular.pages": "Popular landing pages",
               "created.pages": "Created Landing pages",
               "device.granularity": "Device granularity"
           },
           "Point Widgets": {
               "points.in.time": "Points in time"
           },
           "Form Widgets": {
               "submissions.in.time": "Submissions in time",
               "top.submission.referrers": "Top submission referrers",
               "top.submitters": "Top submitters",
               "created.forms": "Created forms"
           },
           "Email Widgets": {
               "emails.in.time": "Emails in time",
               "sent.email.to.contacts": "Sent email to contacts",
               "most.hit.email.redirects": "Most hit email redirects",
               "ignored.vs.read.emails": "Ignored vs read",
               "upcoming.emails": "Upcoming emails",
               "most.sent.emails": "Most sent emails",
               "most.read.emails": "Most read emails",
               "created.emails": "Created emails",
               "device.granularity.email": "Devices for emails read",
               "emails.best.hours": "Best email read hours "
           },
           "Asset Widgets": {
               "asset.downloads.in.time": "Downloads in time",
               "unique.vs.repetitive.downloads": "Unique vs repetitive downloads",
               "popular.assets": "Popular assets",
               "created.assets": "Created assets"
           },
           "Campaign Widgets": {
               "events.in.time": "Events triggered in time",
               "leads.added.in.time": "Leads added in time"
           },
           "Report Widgets": {
               "report": "Report Graph"
           },
           "Stage Widgets": {
               "stages.in.time": "Stages in time"
           }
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
   * - ``success``
     - integer
     - ``1`` when the request succeeds
   * - ``types``
     - object
     - Widget types grouped by feature. Each key is a translated group name, and each value is an object that maps each widget type to its translated name. Use the widget type, such as ``submissions.in.time``, as ``TYPE`` in :ref:`Get widget data <get widget data>`

.. vale off

.. _get widget data:

Get widget data
***************

.. vale on

Retrieves the data for a widget type.

.. code-block:: php

   <?php

   //...
   $options = [
       'dateFrom' => '2026-01-01',
       'dateTo'   => '2026-05-31',
       'timeUnit' => 'm',
   ];

   $data = $dataApi->get('submissions.in.time', $options);

.. vale off

HTTP request
============

.. vale on

``GET /data/TYPE?dateFrom=2026-01-01&dateTo=2026-05-31&timeUnit=m``

Replace ``TYPE`` with a widget type from :ref:`List widget types <list widget types response>`.

Query parameters
----------------

.. list-table::
   :widths: 20 20 60
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``dateFrom``
     - string
     - Start of the date range, in a format that PHP's ``DateTime`` class accepts, such as ``2026-01-01`` or ``2026-01-01 00:00:00``. Defaults to the current date and time
   * - ``dateTo``
     - string
     - End of the date range, in the same format as ``dateFrom``. Defaults to the current date and time
   * - ``timezone``
     - string
     - PHP time zone identifier that Mautic uses to interpret ``dateFrom`` and ``dateTo``, such as ``America/New_York``
   * - ``timeUnit``
     - string
     - Time unit for line chart widgets - ``s`` for seconds, ``i`` for minutes, ``H`` for hours, ``d`` for days, ``W`` for weeks, ``m`` for months, or ``Y`` for years. Defaults to ``Y``
   * - ``dateFormat``
     - string
     - PHP date format for line chart labels, such as ``M Y``. Defaults to a format that matches ``timeUnit``
   * - ``dataFormat``
     - string
     - Set to ``raw`` to return the data without chart formatting. Refer to :ref:`Raw data format <raw data format>`
   * - ``limit``
     - integer
     - Maximum number of rows for table widgets, such as ``top.submitters``. Without it, the widget calculates the number of rows from ``height``
   * - ``height``
     - integer
     - Widget height in pixels. Mautic sets ``chartHeight`` to this value minus 80, and uses it to calculate the default ``limit``. Defaults to ``300``
   * - ``cacheTimeout``
     - integer
     - Number of minutes that Mautic keeps the widget data in its cache
   * - ``filter``
     - object
     - Widget-specific filters, passed as ``filter[KEY]=VALUE``. Refer to :ref:`Widget-specific parameters <widget-specific parameters>`
   * - ``dataset``
     - array
     - Widget-specific datasets, passed as ``dataset[]=VALUE``. Refer to :ref:`Widget-specific parameters <widget-specific parameters>`

Response
========

* Returns ``200 OK`` when the request successfully retrieves the widget data.
* Returns ``400 Bad Request`` when ``timeUnit`` isn't one of the supported time units.
* Returns ``404 Not Found`` when the widget type doesn't exist or the widget doesn't return any data.

Line chart widgets return the chart labels and datasets in the structure that the Chart.js library uses.

.. code-block:: json

   {
       "success": 1,
       "cached": false,
       "execution_time": 0.043900966644287,
       "data": {
           "chartType": "line",
           "chartHeight": 220,
           "chartData": {
               "labels": [
                   "Jan 2026",
                   "Feb 2026",
                   "Mar 2026",
                   "Apr 2026",
                   "May 2026"
               ],
               "datasets": [
                   {
                       "label": "Submission Count",
                       "data": [
                           12,
                           6,
                           0,
                           0,
                           0
                       ],
                       "backgroundColor": "rgba(78,93,157,0.1)",
                       "borderColor": "rgba(78,93,157,0.8)",
                       "pointHoverBackgroundColor": "rgba(78,93,157,1)",
                       "pointHoverBorderColor": "rgba(78,93,157,1)"
                   }
               ]
           }
       }
   }

.. _raw data format:

Raw data format
---------------

With ``dataFormat=raw``, line chart widgets return an object for each dataset. Each key is a chart label, and each value is the data point for that label. Table widgets that provide raw rows, such as ``top.submitters``, return those rows. Other widgets return the same data as without ``dataFormat``.

``GET /data/submissions.in.time?dateFrom=2026-01-01&dateTo=2026-05-31&timeUnit=m&dataFormat=raw``

.. code-block:: json

   {
       "success": 1,
       "cached": false,
       "execution_time": 0.039958000183105,
       "data": {
           "Submission Count": {
               "Jan 2026": 12,
               "Feb 2026": 6,
               "Mar 2026": 0,
               "Apr 2026": 0,
               "May 2026": 0
           }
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
   * - ``success``
     - integer
     - ``1`` when the request succeeds
   * - ``cached``
     - boolean
     - ``true`` when Mautic returns the widget data from its cache
   * - ``execution_time``
     - float
     - Number of seconds that Mautic took to generate the response
   * - ``data``
     - object
     - Widget data. The structure depends on the widget type and ``dataFormat``. Line and pie chart widgets return ``chartType``, ``chartHeight``, and ``chartData``. Table widgets return ``headItems``, which holds the column headings as translation keys, and ``bodyItems``, which holds the rows

.. vale off

.. _widget-specific parameters:

Widget-specific parameters
**************************

.. vale on

Some widgets accept filters and datasets in addition to the :ref:`query parameters <get widget data>` that every widget accepts.

Email widget filters
====================

The ``emails.in.time``, ``sent.email.to.contacts``, and ``most.hit.email.redirects`` widgets accept these filters:

.. list-table::
   :widths: 20 20 60
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``filter[companyId]``
     - integer
     - Includes only Emails sent to Contacts in this Company
   * - ``filter[campaignId]``
     - integer
     - Includes only Emails that this Campaign sent
   * - ``filter[segmentId]``
     - integer
     - Includes only Emails sent to Contacts in this Segment

``GET /data/sent.email.to.contacts?dateFrom=2026-01-01&dateTo=2026-05-31&filter[campaignId]=3&filter[segmentId]=5&limit=10``

Emails in time datasets
=======================

The ``emails.in.time`` widget returns one dataset for each type of Email statistic that you request. Select the datasets with ``filter[flag]``, ``dataset[]``, or both. The response includes each dataset that either parameter selects. Without ``filter[flag]``, the response always includes the ``sent`` dataset.

The ``dataset[]`` parameter accepts these values:

* ``sent``
* ``opened``
* ``failed``
* ``clicked``
* ``unsubscribed``
* ``bounced``

The ``filter[flag]`` parameter accepts a single value that selects one or more datasets:

.. list-table::
   :widths: 40 60
   :header-rows: 1

   * - Value
     - Datasets
   * - ``all``
     - ``sent``, ``opened``, ``failed``, ``clicked``, ``unsubscribed``, and ``bounced``
   * - ``sent_and_opened_and_failed``
     - ``sent``, ``opened``, and ``failed``
   * - ``sent_and_opened``
     - ``sent`` and ``opened``
   * - ``opened``, ``failed``, ``clicked``, ``unsubscribed``, or ``bounced``
     - The dataset with the same name

``GET /data/emails.in.time?dateFrom=2026-01-01&dateTo=2026-05-31&timeUnit=m&filter[companyId]=2&dataset[]=opened&dataset[]=clicked``

Report widget
=============

The ``report`` widget requires ``filter[graph]``. Set it to the ID of the Report and the name of a graph that the Report includes, separated by a colon, such as ``filter[graph]=REPORT_ID:GRAPH_NAME``.
