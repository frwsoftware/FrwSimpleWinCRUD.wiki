Welcome to the FrwSimpleWinCRUD wiki!

             object pk = "1";
            JExampleDto dto = Dm.Instance.Find<JExampleDto>(pk);
            if (dto == null)
            {
                dto = Dm.Instance.EmptyObject<JExampleDto>(null);
            }
            Dm.Instance.SaveObject(dto);
