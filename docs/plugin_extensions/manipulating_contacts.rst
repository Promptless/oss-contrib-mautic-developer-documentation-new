.. vale off

Manipulating Contacts
#####################

.. vale on

Many Plugins that extend Mautic manipulate Contacts in one way or another. Here's how to obtain the current Contact and work with Contact data.

.. note::

   Mautic's code base still uses the earlier name for Contacts - for example, the ``lead`` model key and the ``Lead`` entity.

Obtain the ``Mautic\LeadBundle\Model\LeadModel`` to read and set the currently tracked Contact. Inject it directly into your service, or use the ``getModel('lead')`` helper in a controller:

.. code-block:: php

    <?php

    use Mautic\LeadBundle\Entity\Lead;
    use Mautic\LeadBundle\Model\LeadModel;

    /** @var LeadModel $leadModel */
    $leadModel = $this->getModel('lead');

    /** @var Lead $currentLead */
    $currentLead = $leadModel->getCurrentLead();

    // Pass true to obtain the tracking ID as well.
    [$currentLead, $trackingId, $trackingIdIsNewlyGenerated] = $leadModel->getCurrentLead(true);

    // Set the currently tracked Contact and generate tracking cookies.
    $lead = new Lead();
    // ...
    $leadModel->setCurrentLead($lead);

    // Set a Contact for system use - for events that call getCurrentLead() - without generating tracking cookies.
    $leadModel->setSystemCurrentLead($lead);

Contact tracking
****************

Mautic tracks Contacts with two cookies. The first records the ID that Mautic tracks the Contact under. The second tracks the Contact's activity for the current session. It defaults to 30 minutes and resets on each interaction. ``mautic_session_id`` holds the Contact's current session ID, which in turn names the cookie that holds the Contact's ID.

Mautic also places a cookie named ``mtc_id`` on any domain that embeds ``mtc.js`` and that Mautic's CORS settings allow. It contains the ID of the currently tracked Contact.

.. vale off

Creating new Contacts
*********************

.. vale on

To create a new Contact, use the ``Mautic\LeadBundle\Entity\Lead`` entity. Before saving, you can inspect the unique identifier fields to detect and merge duplicate Contacts:

.. code-block:: php

    <?php

    // Generate a completely new Contact.
    $lead = new Lead();
    $lead->setNewlyCreated(true);

    // The new or updated field values.
    $leadFields = [
        'firstname' => 'Bob',
        // ...
    ];

    // Optionally check identifier fields to determine whether the Contact is unique.
    $uniqueLeadFields    = $this->getModel('lead.field')->getUniqueIdentifierFields();
    $uniqueLeadFieldData = array_intersect_key($leadFields, $uniqueLeadFields);

    if ($uniqueLeadFieldData) {
        $existingLeads = $this->entityManager
            ->getRepository(Lead::class)
            ->getLeadsByUniqueFields($uniqueLeadFieldData);

        if (!empty($existingLeads)) {
            // A match was found, so merge the two Contacts.
            $lead = $leadModel->mergeLeads($lead, $existingLeads[0]);
        }
    }

    // Set the Contact's data.
    $leadModel->setFieldValues($lead, $leadFields);

    // Save the entity.
    $leadModel->saveEntity($lead);

    // Set the updated Contact as the currently tracked one.
    $leadModel->setCurrentLead($lead);
