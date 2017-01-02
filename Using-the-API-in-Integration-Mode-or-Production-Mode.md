When Creating a new UPS Object, add a `(bool) $integration` variable after your credentials :

        $api = new Ups\Shipping($accessKey, $userId, $password, $integration); 

**Integration/Development Mode** : Set `$integration` on `true`.