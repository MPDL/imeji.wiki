This page contains the release-checklists for imeji. <br>
Each checklist consists of all things that are necessary and crucial for the delivery of the actual release version.

# Release checklists

## imeji 4.3
* Delivery of the css files (#954)
* Do a re-index after system start. (#960, #963)
  Admin > Tools > Search > RE-INDEX 
* Recalculate web images and thumbnails. (#833) 
  Admin > Tools > Recalculate web image and thumbnail 
* Activate the "configure email content" option. (#1048)
  Admin > Tools > Set email content editable / reset edited content > "EMAIL CONTENT"


## imeji 4.4
* New property in imeji.properties: elastic.url=http://localhost:9200
  * All other elastic properties can be removed

* Changes in search - to be tested
* ElasticSortFactory
*  public static SortBuilder build(SortCriterion sort) {
		if (sort == null) {
			// return defaultSort;
			return null;
		}
*  icludes null checks in
*  ElasticSortFactory.build(List<SortCriterion> sortCriteria)
*  ElasticSearch.searchElasticSearch(SearchQuery query, List<SortCriterion> sortCriteria, User user,
			String folderUri, int from, int size, boolean addFacets)