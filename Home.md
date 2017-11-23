
`import xml.etree.ElementTree as ET`


`my_namespaces = dict([`
    `node for _, node in ET.iterparse(`
        `"rdf.rdf",events=["start-ns"])`
`])`

`from pprint import pprint`
`#pprint(my_namespaces)`

`tree = ET.parse('rdf.rdf')`
`root = tree.getroot()`
`#print(root.findall('rdf:RDF', my_namespaces))`

`elemList = []`

`for elem in tree.iter():`
    `elemList.append(elem.text)`

`# now I remove duplicities - by convertion to set and back to list`
`#elemList = list(set(elemList))`

`# Just printing out the result`
`pprint(elemList)`