- [ ] [us-ak-sitka](us-ak-sitka)
- [ ] [us-ca-el_dorado_county](https://github.com/openaddresses/openaddresses/blob/master/sources/us-ca-el_dorado_county.json)
- [ ] [us-ca-humboldt_county](http://humboldtgov.org/276/GIS-Data-Download)
- [ ] [us-de](http://firstmap.gis.delaware.gov/arcgis/rest/services/PlanningCadastre/DE_Parcels/MapServer) (Kent, New Castle, Sussex Counties)
- [ ] [us-ny-westchester](http://giswww.westchestergov.com/wcgis/MunTaxParcels.htm)

### Existing open parcel resources

* [Federal parcels](http://www.geocommunicator.gov/GeoComm/lsis_home/home/)
* OKFdn has a list of US cities with open parcel data: http://us-city.census.okfn.org/dataset/parcels

#### Checked but not very promising: 
* Fairview Industries has a [map of parcel data](http://fairview-industries.com/page7/page7.html) but iandees [reports](https://github.com/openaddresses/machine/issues/77#issuecomment-77898280) on 2015/03/09 that many of the URLs 404
* The [GIS Inventory System](http://gisinventory.net/map.html?map_view=national_cadastral_map&cad_map_view=2#3/45.35/-111.35) from the National States Geographic Information Council has coverage of hundreds of areas

### Potential parcel exploration workflows

1. Pull all sources with geometry type `Polygon` (leave out `Polygon 2.5D` for now) 
2. Skim through fields and file names for indications they _aren't_ parcel data (unless trend suggests most aren't) 
