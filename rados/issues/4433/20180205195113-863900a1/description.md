Serializing reads per pg is unnecessary, and degrades performance any time more than one client, or the same client, wants to read the same object.
