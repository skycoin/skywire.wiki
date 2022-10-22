This document is WIP and references features which are not currently released

As a replacement for the previous whitelisting system, a method was created for setting the reward address per visor in a file (`reward.txt`) which is served via dmsghttp. An additional file (`system.json`) is created at runtime with system hardware information. Transport log files in csv format are generated as transports are established. Logs are updated with the bandwidth passed along the transport.

### DMSGHTTP logserver root
```
/
├── reward.txt
├── 10-19-22.csv
├── 10-20-22.csv
├── 10-21-22.csv
└── system.json

```

### Reward setting

reward setting can either be done manually or with
```
sudo skywire-cli priv set <skycoin-address>
```

the file is written to `/opt/skywire/local/reward.txt`

the setting can be verified with

```
skywire-cli config priv get
```
or
```
skywire-cli visor priv get
```

### Transport logs

Transport logs are generated in csv format

below is an example

```
tp_id,recv,sent,time_stamp
32c6b43a-1ea8-0650-835f-4ffb24916bd8,710,3250,2022-10-10T18:52:09.950031713Z

```

### System hardware survey
the hardware survey is reated automatically on visor startup.

the file is written to `/opt/skywire/local/system.json`

an example of this file

```
{
	"UUID": "70ed723c-db06-455b-a823-cda62fdb9ee5",
	"PubKey": "035d99d82196585df66dd416acde8fabe028903053945395c277c082932f630d6e",
	"Disks": {
		"total_size_bytes": 3760783810560,
		"disks": [
			{
				"name": "nvme0n1",
				"size_bytes": 512110190592,
				"physical_block_size_bytes": 512,
				"drive_type": "ssd",
				"removable": false,
				"storage_controller": "nvme",
				"bus_path": "pci-0000:01:00.0-nvme-1",
				"vendor": "unknown",
				"model": "SPCC M.2 PCIe SSD",
				"serial_number": "2A1407950FDE00144440",
				"wwn": "nvme.1987-3241313430373935304644453030313434343430-53504343204d2e32205043496520535344-00000001",
				"partitions": [
					{
						"name": "nvme0n1p1",
						"label": "unknown",
						"mount_point": "/mnt/nvme0n1p1",
						"size_bytes": 512104884224,
						"type": "ext4",
						"read_only": false,
						"uuid": "06f46744-01"
					}
				]
			},
			{
				"name": "sda",
				"size_bytes": 128035676160,
				"physical_block_size_bytes": 512,
				"drive_type": "ssd",
				"removable": false,
				"storage_controller": "scsi",
				"bus_path": "pci-0000:00:1f.2-ata-1.0",
				"vendor": "ATA",
				"model": "JAJS600M128C",
				"serial_number": "30040655310",
				"wwn": "0x5000000000002e39",
				"partitions": [
					{
						"name": "sda1",
						"label": "unknown",
						"mount_point": "/",
						"size_bytes": 128033659904,
						"type": "ext4",
						"read_only": false,
						"uuid": "72295fef-01"
					}
				]
			},
			{
				"name": "sdb",
				"size_bytes": 1000204886016,
				"physical_block_size_bytes": 4096,
				"drive_type": "hdd",
				"removable": false,
				"storage_controller": "scsi",
				"bus_path": "pci-0000:00:1f.2-ata-2.0",
				"vendor": "ATA",
				"model": "WDC_WD10EURX-61UY4Y0",
				"serial_number": "WD-WCC4J1FTPZKE",
				"wwn": "0x50014ee262644326",
				"partitions": []
			},
			{
				"name": "sdc",
				"size_bytes": 120034123776,
				"physical_block_size_bytes": 512,
				"drive_type": "ssd",
				"removable": false,
				"storage_controller": "scsi",
				"bus_path": "pci-0000:00:1f.2-ata-3.0",
				"vendor": "ATA",
				"model": "SanDisk_SDSSDA120G",
				"serial_number": "174470463509",
				"wwn": "0x5001b444a9bb77cd",
				"partitions": [
					{
						"name": "sdc1",
						"label": "unknown",
						"mount_point": "/boot1",
						"size_bytes": 536870912,
						"type": "ext4",
						"read_only": false,
						"uuid": "570655b4-01"
					},
					{
						"name": "sdc2",
						"label": "files",
						"mount_point": "/home1",
						"size_bytes": 119495720960,
						"type": "ext4",
						"read_only": false,
						"uuid": "570655b4-02"
					}
				]
			},
			{
				"name": "sdd",
				"size_bytes": 2000398934016,
				"physical_block_size_bytes": 512,
				"drive_type": "hdd",
				"removable": false,
				"storage_controller": "scsi",
				"bus_path": "pci-0000:00:1f.2-ata-5.0",
				"vendor": "ATA",
				"model": "WDC_WD20EVDS-63T3B0",
				"serial_number": "WD-WCAVY3707401",
				"wwn": "0x50014ee20473d45a",
				"partitions": []
			},
			{
				"name": "sdf",
				"size_bytes": 0,
				"physical_block_size_bytes": 512,
				"drive_type": "hdd",
				"removable": true,
				"storage_controller": "scsi",
				"bus_path": "pci-0000:00:14.0-usb-0:4:1.0-scsi-0:0:0:0",
				"vendor": "Generic",
				"model": "STORAGE_DEVICE",
				"serial_number": "000000001532",
				"wwn": "unknown",
				"partitions": []
			}
		]
	},
	"Product": {
		"family": "To be filled by O.E.M.",
		"name": "System Product Name",
		"vendor": "System manufacturer",
		"serial_number": "System Serial Number",
		"uuid": "306d1ca0-d7da-11dd-b04f-60a44c5e9768",
		"sku": "SKU",
		"version": "System Version"
	},
	"Memory": {
		"total_physical_bytes": 34091302912,
		"total_usable_bytes": 33333567488,
		"supported_page_sizes": [
			2097152
		],
		"modules": null
	}
}
```