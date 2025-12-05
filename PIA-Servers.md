# Server List

Use the below table to specify the region for your container by using the environment variable `-e PIA_REGION="netherlands"`

Taken from the list of [PIA regions](https://www.privateinternetaccess.com/vpn-server#servers-table) and formatted for use with the container e.g. _ in place of spaces, so DE Berlin becomes de_berlin

Port forwarding is supported on most PIA servers, but attempting to enable it on a server where it is not available will cause the container to fail to start. To toggle port forwarding, use the environment variable `-e PORT_FORWARDING=true` to enable or `-e PORT_FORWARDING=false` to disable the feature.

| PIA_REGION | Full Server Name | Port Forwarding |
| ------ | ---------------- | --------------- |
| andorra | Andorra | Yes |
| united_arab_emirates | United Arab Emirates | Yes |
| albania | Albania | Yes |
| argentina | Argentina | Yes |
| au_sydney | AU Sydney | Yes |
| au_melbourne | AU Melbourne | Yes |
| au_perth | AU Perth | Yes |
| austria | Austria | Yes |
| bahamas | Bahamas | Yes |
| bangladesh | Bangladesh | Yes |
| brazil | Brazil | Yes |
| belgium | Belgium | Yes |
| ca_montreal | CA Montreal | Yes |
| ca_ontario | CA Ontario | Yes |
| ca_toronto | CA Toronto | Yes |
| ca_vancouver | CA Vancouver | Yes |
| cambodia | Cambodia | Yes |
| china | China | Yes |
| cyprus | Cyprus | Yes |
| czech_republic | Czech Republic | Yes |
| de_berlin | DE Berlin | Yes |
| de_frankfurt | DE Frankfurt | Yes |
| denmark | DK Copenhagen | Yes |
| algeria | Algeria | Yes |
| estonia | Estonia | Yes |
| egypt | Egypt | Yes |
| finland | Finland | Yes |
| france | France | Yes |
| georgia | Georgia | Yes |
| greece | Greece | Yes |
| greenland | Greenland | Yes |
| hong_kong | Hong Kong | Yes |
| hungary | Hungary | Yes |
| india | India | Yes |
| ireland | Ireland | Yes |
| iceland | Iceland | Yes |
| israel | Israel | Yes |
| italy | IT Milano | Yes |
| japan | JP Tokyo | Yes |
| kazakhstan | Kazakhstan | Yes |
| liechtenstein | Liechtenstein | Yes |
| lithuania | Lithuania | Yes |
| luxembourg | Luxembourg | Yes |
| latvia | Latvia | Yes |
| macao | Macao | Yes |
| malta | Malta | Yes |
| isle_of_man | Isle of Man | Yes |
| moldova | Moldova | Yes |
| mexico | Mexico | Yes |
| macedonia | Macedonia | Yes |
| monaco | Monaco | Yes |
| mongolia | Mongolia | Yes |
| montenegro | Montenegro | Yes |
| morocco | Morocco | Yes |
| nigeria | Nigeria | Yes |
| netherlands | Netherlands | Yes |
| norway | Norway | Yes |
| new_zealand | New Zealand | Yes |
| panama | Panama | Yes |
| philippines | Philippines | Yes |
| poland | Poland | Yes |
| portugal | Portugal | Yes |
| qatar | Qatar | Yes |
| romania | Romania | Yes |
| serbia | Serbia | Yes |
| saudi_arabia | Saudi Arabia | Yes |
| singapore | Singapore | Yes |
| slovakia | Slovakia | Yes |
| bulgaria | Bulgaria | Yes |
| spain | ES Madrid | Yes |
| sri_lanka | Sri Lanka | Yes |
| sweden | SE Stockholm | Yes |
| switzerland | Switzerland | Yes |
| taiwan | Taiwan | Yes |
| turkey | Turkey | Yes |
| ukraine | Ukraine | Yes |
| uk_london | UK London | Yes |
| uk_manchester | UK Manchester | Yes |
| uk_southampton | UK Southampton | Yes |
| us_atlanta | US Atlanta | No |
| us_california | US California | No |
| us_chicago | US Chicago | No |
| us_denver | US Denver | No |
| us_florida | US Florida | No |
| us_houston | US Houston | No |
| us_las_vegas | US Las Vegas | No |
| us_east | US East | No |
| us_new_york | US New York | No |
| us_seattle | US Seattle | No |
| us_silicon_valley | US Silicon Valley | No |
| us_texas | US Texas | No |
| us_washington_dc | US Washington DC | No |
| us_west | US West | No |
| venezuela | Venezuela | Yes |
| vietnam | Vietnam | Yes |
| armenia | Armenia | Yes |
| south_africa | South Africa | Yes |


Updated Dec 2024