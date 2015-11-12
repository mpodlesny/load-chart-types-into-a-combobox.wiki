     Public Sub pubsubLoadChartTypesIntoCombobox(cbo As ComboBox)
        Dim z As New SeriesChartType

        cbo.Items.Clear()

        For Each charttype As String In [Enum].GetNames(z.GetType)
            cbo.Items.Add(charttype)
        Next
     End Sub

We pass in the combobox being used so we can have this as a global public routine. 