The actual BETA developed code base is available via:

- GitHub:

**https://github.com/swaschkut/pan-os-php**


- or via Docker Container:

**docker run  --name panosphp --rm -v ${PWD}:/share -it swaschkut/pan-os-php:develop**



***

Right now the following PAN-OS-PHP util types are implemented:

useable with all actions / filter: [use listactions / listfilters to get more information about the existing once]
- pan-os-php type=address in=sase-api://{{tsg_id}} location=any
- pan-os-php type=service in=sase-api://{{tsg_id}} location=any
- pan-os-php type=tag in=sase-api://{{tsg_id}} location=any

only available with 'actions=display'
- pan-os-php type=rule ruletype=security in=sase-api://{{tsg_id}} location=any
- pan-os-php type=schedule in=sase-api://{{tsg_id}} location=any


***

partial config extraction
- pan-os-php type=upload in=sase-api://{{tsg_id}} out=cloudmangement.xml