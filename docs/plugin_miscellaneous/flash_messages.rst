Flash messages
##############

The ``Mautic\CoreBundle\Service\FlashBag`` service manages flash messages - the alerts Mautic shows after an action. It handles translation and message levels, and can optionally add a matching entry to the notification center.

From a controller
*****************

.. vale off

Controllers that extend one of :ref:`Mautic's common controllers<plugins/mvc:Controllers>` can use the ``addFlash()`` helper:

.. vale on

.. code-block:: php

    <?php

    $this->addFlash(
        'mautic.translation.key',
        ['%placeholder%' => 'some text'],
        'notice',   // Notification type
        'flashes'   // Translation domain
    );

From a service
**************

From a model or any other service, inject ``Mautic\CoreBundle\Service\FlashBag`` and call ``add()``:

.. code-block:: php

    <?php

    use Mautic\CoreBundle\Service\FlashBag;

    final class ExampleService
    {
        public function __construct(private FlashBag $flashBag)
        {
        }

        public function notify(): void
        {
            $this->flashBag->add(
                'mautic.translation.key',
                ['%placeholder%' => 'some text'],
                FlashBag::LEVEL_NOTICE,
                'flashes'
            );
        }
    }

Notifications
*************

Mautic also has a notification center. By default, adding a flash message also adds a notification, but you can add one manually. Controllers can use the ``addNotification()`` helper, while models and other services can inject the notification model - ``Mautic\CoreBundle\Model\NotificationModel`` - and call ``addNotification()`` on it.
