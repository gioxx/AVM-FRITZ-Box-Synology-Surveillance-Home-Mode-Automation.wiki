Puoi chiaramente scegliere di utilizzare un nome utente che non corrisponda ad `api_user` come riportato nell’articolo, dovrai però ricordarti di modificare quel `SYNO_SS_USER="api_user";` in `switch_homemode.sh`, oltre che eventuali operazioni programmate nell’Utilità di pianificazione del NAS. Aggiungi poi, sempre in `switch_homemode.sh`, tutto il blocco relativo ai file di stato e il richiamo dello script PHP:

`## State file configuration (don't touch anything if not necessary)`  
`STATEFILE='/var/services/homes/api_user/synohomemode.state';`  
`RETRYFILE='/var/services/homes/api_user/synohomemode.retry';`  
`CHECKFRITZ='/usr/local/bin/php70 /var/services/homes/api_user/fritz_activemac.php';`

dove al posto di `api_user` dovrai chiaramente inserire il nome utente da te scelto.