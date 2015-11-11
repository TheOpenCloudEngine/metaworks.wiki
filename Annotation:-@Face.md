# @Face Annotation

Face annotation provides rendering hints such as EJS (Embedded Java Script) template or Face class.

## Options

* **ejsPath** is the relative url path for accessing EJB template (.ejs)

		@Face(
				ejsPath="dwr/metaworks/org/uengine/codi/mw3/model/IWorkItem.ejs",
				ejsPathForArray="dwr/metaworks/org/uengine/codi/mw3/model/IWorkItem_array.ejs",
				ejsPathMappingByContext=
			{
				"{when: 'new', face: 'dwr/metaworks/org/uengine/codi/mw3/model/IWorkItem_edit.ejs'}",
				"{when: 'edit', face: 'dwr/metaworks/org/uengine/codi/mw3/model/IWorkItem_edit.ejs'}",
			}		
		
		)

* **faceClass** is UI class for rendering this object. The prototype of face class is org.metaworks.Face interface:

		package org.metaworks;

		public interface Face<T> {

			public void setValueToFace(T value);

			public T createValueFromFace();

		}
