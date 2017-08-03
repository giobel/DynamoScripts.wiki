public static List<List<Revit.Elements.Element>> GetElementsOfFamilyType(List<Revit.Elements.Element> types)
        {
            Document doc = DocumentManager.Instance.CurrentUIDocument.Document;
            List<Element> elems = new List<Element>();
            List<Element> activeElems = new List<Element>();
            List<List<Revit.Elements.Element>> output = new List<List<Revit.Elements.Element>>();

            foreach(Revit.Elements.Element x in types)
            {
                List<Revit.Elements.Element> list = new List<Revit.Elements.Element>();
                FilteredElementCollector catCollector = new FilteredElementCollector(doc);
                BuiltInCategory cat = (BuiltInCategory)Enum.Parse(typeof(BuiltInCategory), x.GetCategory.Id.ToString());
                catCollector.OfCategory(cat);

                foreach(Element item in catCollector.ToElements())
                {                    
                    if(item.GetTypeId().IntegerValue == x.Id)
                    {
                        Revit.Elements.Element elem = Revit.Elements.ElementWrapper.ToDSType(item, true);
                        list.Add(elem);
                    }
                }

                if (list.Count != 0)
                    output.Add(list);
            }
            return output;
        }