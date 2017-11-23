from io import StringIO
import xml.etree.ElementTree as ET


my_namespaces = dict([
    node for _, node in ET.iterparse(
        "rdf.xml",events=["start-ns"])
])

from pprint import pprint
pprint(my_namespaces)

tree = ET.parse('rdf.xml')
print tree
root = tree.getroot()
print(root.findall('owl:Class', my_namespaces))
