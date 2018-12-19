# Copia dei moduli
Non è necessaria, dovrebbe funzionarti già abilitando le estensioni nel file php.ini, ma in caso di necessità puoi copiare le estensioni nella usr/local/lib.

`cp /volume1/@appstore/PHP7.0/usr/local/lib/php70/modules/curl.so /usr/local/lib/php70/modules/`

`cp /volume1/@appstore/PHP7.0/usr/local/lib/php70/modules/soap.so /usr/local/lib/php70/modules/`

# Attivazione delle estensioni
`vi /usr/local/etc/php70/php.ini`

Cerca _extension_dir = "/usr/local/lib/php70/modules"_, quindi aggiungi subito sotto l'abilitazione delle due estensioni:

`extension=soap.so`

`extension=curl.so`

Salva il file e chiudilo. Torna ora nel Gestore Pacchetti di Synology e riavvia PHP 7.