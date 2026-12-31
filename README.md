# Sbloccare un Sunmi V2 ex‑Deliveroo (MediaTek MT6739)

Guida **verificata sul campo** per riprendere il pieno controllo di un **Sunmi V2**
venduto usato ma ancora legato a un gestore (es. Deliveroo / rom partner): toglierne i
servizi gestiti, riattivare l'installazione delle app e abilitare ADB, **mantenendo
funzionante la stampante termica integrata**.

L'approccio vale in generale per un Sunmi V2 (o terminale Sunmi su MT6739) bloccato da
un profilo gestito/MDM e con ADB non autorizzabile.

> ⚠️ Operazioni a proprio rischio: si riscrivono partizioni del dispositivo. Un backup
> completo è **obbligatorio** prima di qualsiasi flash. Qui c'è solo il percorso che ha
> funzionato, senza i vicoli ciechi.

---

## Dispositivo di riferimento

| | |
|---|---|
| Modello | Sunmi V2 (stampante termica 58 mm integrata) |
| SoC | MediaTek MT6739 |
| Android | 7.1.1 (API 25), build **user** |
| Scheda | SP3900_MB_PCB_V1 |
| Blocco di origine | profilo gestito da partner (es. Deliveroo) |

Sintomi tipici di partenza:

- ADB resta `unauthorized` e il popup RSA "Consenti debug USB?" **non compare mai**;
- l'installazione di un APK dal dispositivo viene negata (errore tipo
  `202 … forbidden by server`), toccando il file, da uno store o da F‑Droid;
- nessun accesso root.

---

## Il nodo da capire (altrimenti si perde tempo)

Tre cause, in quest'ordine, spiegano il blocco:

1. **Le installazioni fatte dal dispositivo sono bloccate da un controllo del gestore**
   (quello che risponde `forbidden by server`). Succede toccando l'APK, da uno store o
   da F‑Droid. L'unica via che lo scavalca è **`adb install` dal PC** → serve ADB
   funzionante.
2. **ADB resta `unauthorized`**: su build *user* il popup di autorizzazione RSA è
   disabilitato e `ro.adb.secure=1` **non si aggira** scrivendo in `build.prop` (le
   proprietà del ramdisk vengono caricate prima e vincono).
3. **Ogni modifica a `system` viene annullata all'avvio da dm‑verity** (verifica
   d'integrità con correzione automatica). Per questo *qualsiasi* patch al `system.img`
   — incluse le chiavi ADB — sembra "non avere effetto": il flash riesce, ma il
   dispositivo ripristina l'originale durante il boot.

**La chiave di volta è disattivare dm‑verity nel `boot.img`.** Fatto quello, le
modifiche a `system` restano e si può autorizzare ADB dall'interno del sistema.

> Nota (non è la causa, ma fa perdere tempo): su Android 7.1 un APK con la sola **firma
> v2** si installa senza problemi; non serve la v1. E `apksigner verify` stampa
> `v1 scheme: false` anche quando la firma v1 c'è, se si passa `--min-sdk-version 25`.
> Non usare quella riga per diagnosticare un "App non installata".

---

## Strumenti

- **mtkclient** — exploit BROM per MT6739, legge/scrive le partizioni.
- **Linux o WSL** con `python3`, `gzip`, `cpio` (per aprire e richiudere il ramdisk).
- **platform‑tools** (`adb`) sul PC.
- Il **preloader** del dispositivo per mtkclient.

Nei comandi, adatta i percorsi tra `< >` al tuo sistema:

```
<MTK>      = cartella di mtkclient
<PRELOAD>  = preloader del dispositivo per mtkclient
<WORK>     = cartella di lavoro sul PC
```

---

## 1 · Sblocco BROM e backup (mtkclient)

Il terminale entra in **BROM** da spento: tieni premuto **volume giù** e collega l'USB;
mtkclient lo rileva da solo (nessun filo da staccare durante l'operazione).

```bash
# BACKUP COMPLETO di tutte le partizioni: è l'unica via di ripristino, conservalo
python mtk.py rl <WORK>/backup --preloader <PRELOAD>
```

Dal backup serviranno almeno `boot.img`, `recovery.img`, `system.img`.
Lettura/scrittura di una singola partizione:

```bash
python mtk.py r <partizione> <file>  --preloader <PRELOAD>   # leggi
python mtk.py w <partizione> <file>  --preloader <PRELOAD>   # scrivi
```

Partizioni utili: `boot`, `system`, `recovery`, `preloader`, `lk`.

---

## 2 · Pulizia del system.img

Monta una **copia** del `system.img` e rimuovi i pacchetti gestiti, **lasciando il
servizio di stampa Sunmi** `woyou.aidlservice.jiuiv5` (è la stampante termica: se lo
togli, la stampa smette di funzionare).

```bash
cp system.img system_mod.img                 # lavora sempre su una copia
sudo mount -o loop system_mod.img ~/sunmi_sys
```

Pacchetti tipicamente da rimuovere (telemetria, MDM, store, wizard iniziale), da
`~/sunmi_sys/app` e `~/sunmi_sys/priv-app` — i nomi esatti variano per firmware:

```
SunmiMonitor*  SunmiRemoteCon*  SunmiOTA*  SunmiUserCenter*  SunmiWelcome*
SunmiDataService*  SunmiLogTool*  SunmiUserFeedBa*  SunmiAppStore*
SunmiOpenServic*  SunmiPayment*  SunmiLauncher*  SunmiInstructions*
SunmiAgreement*  ManagedProvisioning*  OneTimeInitializer*  GooglePartnerSetup*
```

Un launcher alternativo conviene installarlo **da utente** (con `adb install`, dopo il
passo 6) invece di infilarlo nel system. Smonta quando hai finito di editare:
`sudo umount ~/sunmi_sys`.

---

## 3 · Disattivare dm‑verity nel boot.img

Il `boot.img` del MT6739 è un **Android boot image standard** (header `ANDROID!`,
pagina 2048, kernel + ramdisk gzip): **non** ha "header MTK extra". Il ramdisk si apre
e si richiude con `gzip`/`cpio`. Dentro, in `fstab.mt6739`, la riga del `system` ha
l'opzione `verify`, che va tolta.

```bash
mkdir -p ~/bootwork/rd && cd ~/bootwork

# 1) estrai kernel e ramdisk (offset = 2048 + dimensione kernel allineata a 2048)
python3 - <<'PY'
import struct
d=open('boot.img','rb').read(); ps=2048
ks,rs=struct.unpack('<I',d[8:12])[0],struct.unpack('<I',d[16:20])[0]
ro=ps+((ks+ps-1)//ps)*ps
open('kernel','wb').write(d[ps:ps+ks])
open('ramdisk.gz','wb').write(d[ro:ro+rs])
open('hdr','wb').write(d[:ps])
PY

# 2) apri il ramdisk e togli "verify" dalla riga /system del fstab
cd rd && zcat ../ramdisk.gz | cpio -idm --quiet
sed -i 's#\(/system\s\+ext4\s\+ro\s\+wait\),verify#\1#' fstab.mt6739
grep /system fstab.mt6739          # deve finire con "wait", senza ",verify"

# 3) richiudi il ramdisk
find . | cpio -o -H newc --quiet | gzip -9 > ../ramdisk_new.gz
cd ..

# 4) ricomponi il boot.img aggiornando la dimensione del ramdisk nell'header
python3 - <<'PY'
import struct
hdr=bytearray(open('hdr','rb').read())
k=open('kernel','rb').read(); r=open('ramdisk_new.gz','rb').read()
ps=2048; al=lambda x:((x+ps-1)//ps)*ps
struct.pack_into('<I',hdr,16,len(r))                 # nuova dimensione ramdisk
hdr[576:608]=b'\x00'*32                               # azzera l'id immagine
img=bytes(hdr)+k+b'\x00'*(al(len(k))-len(k))+r+b'\x00'*(al(len(r))-len(r))
open('boot_noverity.img','wb').write(img)
PY
```

> **Perché non `abootimg`**: lo strumento generico ricompone male questo ramdisk e manda
> il terminale in recovery. Il metodo manuale qui sopra (cpio/gzip) produce un'immagine
> che il dispositivo avvia. **Il Sunmi V2 accetta un boot.img non firmato**: verificabile
> riflashando prima il `boot.img` originale con la sola firma rimossa → avvio regolare.

Flasha e prova:

```bash
python mtk.py w boot <WORK>/boot_noverity.img --preloader <PRELOAD>
```

Accendi: deve arrivare al launcher. Se finisce nella recovery del gestore **non toccare
nulla** (vedi Sicurezza), spegni, entra in BROM e riflasha il `boot.img` di backup.

---

## 4 · Autorizzare ADB dall'interno del system

Con dm‑verity spento, si inserisce la **chiave pubblica ADB del PC** nel `system`; un
piccolo file `.rc` la copia a ogni avvio dove `adbd` la cerca. Così ADB autorizza il PC
**senza** bisogno del popup RSA.

La chiave pubblica del PC è in `~/.android/adbkey.pub` (Windows:
`%USERPROFILE%\.android\adbkey.pub`). Usa **solo** la `.pub`, mai la chiave privata.

```bash
sudo mount -o loop system_mod.img ~/sunmi_sys
sudo mkdir -p ~/sunmi_sys/etc/init

# chiave pubblica ADB del PC (una riga tipo "QAAAA...  utente@pc")
sudo cp <percorso>/adbkey.pub ~/sunmi_sys/etc/adb_keys

# all'avvio: copia la chiave dove adbd la cerca
sudo tee ~/sunmi_sys/etc/init/zz_adbkeys.rc >/dev/null <<'RC'
on property:sys.boot_completed=1
    mkdir /data/misc/adb 02750 system shell
    copy /system/etc/adb_keys /data/misc/adb/adb_keys
    chown system shell /data/misc/adb/adb_keys
    chmod 0640 /data/misc/adb/adb_keys
    restorecon /data/misc/adb/adb_keys
RC

# contesto SELinux corretto per i due file
for f in etc/adb_keys etc/init/zz_adbkeys.rc; do
  sudo chown 0:0  ~/sunmi_sys/$f
  sudo chmod 0644 ~/sunmi_sys/$f
  sudo setfattr -n security.selinux -v 'u:object_r:system_file:s0' ~/sunmi_sys/$f
done
sync && sudo umount ~/sunmi_sys
```

> La policy SELinux del dispositivo consente già a `init` di creare
> `/data/misc/adb/adb_keys`: non serve toccare `sepolicy`.

---

## 5 · Flash finale e verifica

Con il terminale spento, in BROM:

```bash
python mtk.py w system <WORK>/system_mod.img --preloader <PRELOAD>
```

Accendi, aspetta il launcher (~30 s), poi dal PC:

```bash
adb kill-server
adb devices
```

Atteso: `<SERIALE>    device` (non più `unauthorized`). ADB è autorizzato **senza**
popup, perché la chiave arriva dal system.

---

## 6 · Installare le app

Ora l'installazione via ADB passa:

```bash
adb install -r <app>.apk
```

Da qui puoi installare launcher, store e il resto. L'installazione *dal dispositivo*
resta bloccata dal controllo del gestore: usa sempre `adb install`.

---

## Note di sicurezza

- **Conserva il backup** di `boot`/`system`/`recovery`: è l'unico ripristino.
- Nella **recovery del gestore** non premere **"Factory Data Reset"** né **"Connect"**:
  possono ricontattare i server e ri‑bloccare il dispositivo.
- Non toccare il blocco del **bootloader**: non serve e rischia la cancellazione dati.
- Reflashare il `boot.img` **originale** riattiva dm‑verity e ADB torna `unauthorized`;
  il boot "buono" è `boot_noverity.img`.
- Non rimuovere il servizio di stampa `woyou.aidlservice.jiuiv5` se vuoi conservare la
  stampante termica.

---

## In sintesi

`sblocco BROM + backup` → `pulizia system (lasciando la stampa)` →
**`dm‑verity OFF nel boot.img`** → `chiave ADB nel system` → `adb install`.
Il passaggio che sblocca davvero tutto è il terzo: finché dm‑verity è attivo, ogni
modifica al system viene annullata al boot.

---

## Parole chiave / sintomi (per chi cerca)

Se sei arrivato qui cercando uno di questi problemi, la guida sopra è la soluzione:

- Sunmi V2 ex Deliveroo sbloccare / liberare / rimuovere Deliveroo
- Sunmi V2 `adb unauthorized`, popup "Consenti debug USB?" non compare
- Sunmi "App non installata" / installazione bloccata / `202 forbidden by server`
- Sunmi V2 MT6739 dm-verity, modifiche a `/system` che non restano dopo il reboot
- MediaTek MT6739 BROM mtkclient backup e flash partizioni
- togliere MDM / profilo gestito da POS Sunmi, mantenere la stampante termica

**English:** unlock / debrand a used Sunmi V2 ex-Deliveroo POS (MediaTek MT6739):
fix `adb unauthorized` with no RSA prompt, bypass the "install forbidden by server"
block, disable dm-verity by removing `verify` from `fstab` in `boot.img` (repacked with
cpio/gzip, not abootimg), inject the ADB public key into `/system`, then `adb install`.
Keeps the built-in thermal printer working.
