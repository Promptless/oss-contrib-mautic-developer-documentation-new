Files
#####

Use this endpoint to list, upload, and delete files in Mautic's images directory and Asset upload directory.

.. _files directories:

Directories
***********

Each endpoint works on one directory, which you set with ``DIR`` in the URL:

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - ``DIR``
     - Directory
   * - ``images``
     - The images directory, set in the System Settings of Mautic's Configuration. Defaults to ``media/images``
   * - ``media``
     - The Asset upload directory, set in the Asset Settings of Mautic's Configuration. Defaults to ``media/files``

Any other ``DIR`` value returns ``406 Not Acceptable``. Uploading a file to ``media`` doesn't create an Asset.

To work with a subdirectory, use one of these options:

* Add the ``subdir`` parameter, such as ``GET /files/images?subdir=logos``. The ``subdir`` value accepts letters, numbers, and ``/`` for nested subdirectories, such as ``logos/2026``. Mautic removes any other character.
* Append the subdirectory to ``DIR``, with a dot in place of each ``/``, such as ``GET /files/images.logos``. The Mautic API library uses this option.

Use only one option in a request. When a request includes ``subdir``, Mautic reads the whole ``DIR`` value as the directory name, so ``images.logos`` returns ``406 Not Acceptable``.

Permissions
***********

The Files endpoints don't require a Role permission. Any request that authenticates with the API can list, upload, and delete files in both directories.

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
   $filesApi = $api->newApi("files", $auth, $apiUrl);

The ``files`` context starts in the ``images`` directory. To work with another directory or a subdirectory, call ``setFolder()`` before the request. The folder applies to every later request on the same object. Always pass a folder, because the default value of ``setFolder()``, ``assets``, isn't a directory that the endpoints accept.

.. vale off

List files
**********

.. vale on

Retrieves the names of the files and subdirectories in a directory.

.. code-block:: php

   <?php

   // Root of the images directory
   $filesApi->setFolder('images');
   $files = $filesApi->getList();

   // logos subdirectory of the images directory
   $filesApi->setFolder('images/logos');
   $files = $filesApi->getList();

   // Root of the Asset upload directory
   $filesApi->setFolder('media');
   $files = $filesApi->getList();

.. vale off

HTTP request
============

.. vale on

* ``GET /files/images``: lists the root of the images directory.
* ``GET /files/images?subdir=logos``: lists the ``logos`` subdirectory of the images directory.
* ``GET /files/media``: lists the root of the Asset upload directory.

This request doesn't require a Role permission.

Query parameters
----------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``subdir``
     - string
     - Path of the subdirectory to list, relative to ``DIR``. Refer to :ref:`Directories <files directories>`

Response
========

* Returns ``200 OK`` when the request successfully retrieves the list.
* Returns ``406 Not Acceptable`` when ``DIR`` isn't ``images`` or ``media``, when the subdirectory doesn't exist, or when Mautic can't write to the directory.
* Returns ``500 Internal Server Error`` when Mautic can't read the directory.

.. code-block:: json

   {
       "files": {
           "3": "0b0f20185251d1c0cd5ff17950213fc9.png",
           "4": "0f530efdf837d3005bd2ab81cc30e878.jpeg",
           "5": "162a694f4101cb06c27c0a0699bd87c4.png",
           "6": "logos"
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
   * - ``files``
     - object
     - Names of the files and subdirectories in the directory, sorted by name. Mautic leaves out hidden files, whose names start with a dot

Each key in ``files`` is the item's position in the directory listing. The keys don't start at ``0`` and can skip numbers, because Mautic removes hidden files from the listing.

.. vale off

Create file
***********

.. vale on

Uploads a file to a directory. Send the file in a ``multipart/form-data`` request, the way a browser sends a file upload field.

.. code-block:: php

   <?php

   $data = [
       'file' => __DIR__.'/mautic-logo.png', // Required. Path to an existing local file
   ];

   // Root of the images directory
   $filesApi->setFolder('images');
   $response = $filesApi->create($data);

   // logos subdirectory of the images directory
   $filesApi->setFolder('images/logos');
   $response = $filesApi->create($data);

   // Root of the Asset upload directory
   $filesApi->setFolder('media');
   $response = $filesApi->create($data);

.. vale off

HTTP request
============

.. vale on

``POST /files/DIR/new``

This request doesn't require a Role permission.

Query parameters
----------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``subdir``
     - string
     - Path of the subdirectory to upload to, relative to ``DIR``. Refer to :ref:`Directories <files directories>`

When the last subdirectory in the path doesn't exist, Mautic creates it. Mautic doesn't create missing parent directories.

POST parameters
---------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``file``
     - file
     - **Required.**

       The file to upload. Mautic accepts the file under any field name. The Mautic API library uses ``file``

Upload one file per request, because the response describes only the last file in the request.

The file's extension must be in **Allowed file extensions** in the Asset Settings of Mautic's Configuration. This setting applies to both directories.

Mautic doesn't keep the original filename. It saves the file under a generated name, with the extension that it detects from the file's content. When Mautic can't detect the extension, it uses the original one. The response returns the new name.

Response
========

* Returns ``200 OK`` when the request successfully uploads the file.
* Returns ``406 Not Acceptable`` when the request contains no file or the file's extension isn't allowed.
* Returns ``406 Not Acceptable`` when ``DIR`` isn't ``images`` or ``media``, Mautic can't write to the directory, or Mautic can't create the subdirectory.

.. code-block:: json

   {
       "file": {
           "link": "https://example.com:443/media/images/2b912b934dd2a4da49a226d0bf68bfea.png",
           "name": "2b912b934dd2a4da49a226d0bf68bfea.png"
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
   * - ``file``
     - object
     - The uploaded file
   * - ``file.link``
     - string
     - URL of the uploaded file, including the port number. Returned only for the ``images`` directory
   * - ``file.name``
     - string
     - Generated name of the uploaded file. Use this name to delete the file

.. vale off

Delete file
***********

.. vale on

Deletes a file from a directory.

.. code-block:: php

   <?php

   // Root of the images directory
   $filesApi->setFolder('images');
   $response = $filesApi->delete($fileName);

   // logos subdirectory of the images directory
   $filesApi->setFolder('images/logos');
   $response = $filesApi->delete($fileName);

   // Root of the Asset upload directory
   $filesApi->setFolder('media');
   $response = $filesApi->delete($fileName);

.. vale off

HTTP request
============

.. vale on

``DELETE /files/DIR/FILE_NAME/delete``

This request doesn't require a Role permission.

Query parameters
----------------

.. list-table::
   :widths: 25 25 50
   :header-rows: 1

   * - Name
     - Type
     - Description
   * - ``subdir``
     - string
     - Path of the subdirectory that contains the file, relative to ``DIR``. Refer to :ref:`Directories <files directories>`

Response
========

* Returns ``200 OK`` when the request successfully deletes the file.
* Returns ``404 Not Found`` when the file doesn't exist.
* Returns ``406 Not Acceptable`` when ``DIR`` isn't ``images`` or ``media``, when the subdirectory doesn't exist, or when Mautic can't write to the directory.
* Returns ``500 Internal Server Error`` when Mautic can't write to the file.

.. code-block:: json

   {
       "success": true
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
     - boolean
     - ``true`` when Mautic deletes the file
