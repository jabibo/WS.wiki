ws3d_grv - Logical to DV Spine		
	Delete source indexes	Delete indexes
	Delete source entity extended properties	Delete entity extended properties
	Delete source attribute extended properties	Delete attribute extended properties
	Remove copy transition source mappings	Collapse source mappings
	Clear attribute properties	Change attribute properties
	Create entity level source mappings from attributes	Redirect entity source mappings
	Set entity labels to current name	Rename entity
	Set attribute labels to current name	Rename attribute
	Define entities as Hubs	Assign entity type
	Set PK on Hub Business keys	Change attribute properties
	Split Hubs that contain Link business keys into Links	Split entities
	Split any Hub to Hub to Links	Split relationships
	Create entity level source mappings from attributes on...	Redirect entity source mappings
	Set Link entity label to current name	Rename entity
	Clear Link business key off Hub Business key	Assign attribute type
	Delete Link business key attributes from Hubs	Delete attributes
	Define entities as Links	Assign entity type
	Set FKs in Link to Business key	Assign attribute type
	Set PKs on Business keys	Change attribute properties
	Define entities as Reference	Assign entity type
	Set PK on referenced attributes in Reference entity	Change attribute properties
	Define entities as Code	Assign entity type
	Set PK on referenced attributes in Code entity	Change attribute properties
	Assign BK to PK in Reference and Code	Assign attribute type
		
ws3d_grv - Create Satelites		
	{Split x attributes} template	Split entities
	{Resolve MAS} template	Add attribute
	Remove other attribute types off MAK attributes	Assign attribute type
	{Add Changing attribute to Satellite Attributes} template	Assign attribute type
	Split Satellites by source mapping sets	Split entities per source mapping set
	Remove non-sourced descriptive attributes	Delete attributes
	Remove any empty Satellites	Delete entities
	Clear Referenced and Code attribute types	Assign attribute type
	Tag BK In Satellites	Assign attribute type
	Reorder attributes on Satellites	Reorder attributes
		
		
ws3d_grv - Hash Key generation		
	Create hub hash keys	Add attribute
	Copy hub hash keys to links and satellites	Add artificial key
	Tag Hub hash keys in Links and Satellites	Assign attribute type
	Create link hash keys	Add attribute
	Copy link hash keys to satellites	Add artificial key
	Tag Link hash keys in Satellites	Assign attribute type
	Create relationships for the Link Hub hash keys to thei...	Add relationship
	Convert hub hash key relations to sources	Add source mappings from FKs
	Delete Link Business key relationships	Delete relationship
	Artificial relationships should be of no type	Assign relationship type
	Delete business key attributes from Satellites	Delete attributes
	Fix PK on Hub	Change attribute properties
	Fix PK on Link	Change attribute properties
	Fix PK on Satellite	Change attribute properties
	Tag Hash Key labels	Rename attribute
	Remove the generated indexes	Delete indexes
