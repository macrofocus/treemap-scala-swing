# TreeMap for Swing (Scala)

The TreeMap API in a Swing application written in Scala 3: a treemap of the 2000 largest public companies, grouped by
sector and industry, sized by market value, colored by profits on a diverging palette, with the company names shrunk to
fit their cells, and a panel of settings (group by, size, color, layout algorithm, rendering) that the treemap follows.

The library is called from Scala as from Java (getters and setters, `java.util` lists). The API calls are in
`Demo.main`:

```scala
val treeMap: AbstractTreeMap[Integer, String] = new DefaultTreeMap[Integer, String](dataFrame)
val model = treeMap.getModel
val settings = model.getSettings
settings.setGroupByColumns(util.Arrays.asList("Sector", "Industry"))
settings.setSizeColumn("Market Value")
settings.setColorColumn("Profits")
model.getColorMap("Profits").setPalette(new PaletteFactory().get("negpos").getPalette)
settings.getColumnSettings("Company").setLabelingResizeTextToFitShape(true)
```

The view of the treemap is a Swing `JComponent`: `treeMap.getComponent.getNativeComponent`.

The data is the Forbes Global 2000 of 2021 (`Forbes Global 2000 - 2021.json`): one row per company, with its sector,
industry, continent, country, market value, revenue, profits and assets.

## Run

Requires a JDK 17 or later.

```
./gradlew run
```

## Within the Macrofocus repository

```
./gradlew :treemap-scala-swing:run
```

uses the sources of the libraries instead of their release (`localDependencies=true`).

The developer guide of the TreeMap libraries: https://www.treemap.com/documentation/libraries/
