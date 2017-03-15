Imports System.Windows.Forms
Imports System.IO
Public Class frmPrincipal

    Private Sub ShowNewForm(ByVal sender As Object, ByVal e As EventArgs) Handles NewWindowToolStripMenuItem.Click
        ' Create a new instance of the child form.
        Dim ChildForm As New System.Windows.Forms.Form
        ' Make it a child of this MDI form before showing it.
        ChildForm.MdiParent = Me

        m_ChildFormNumber += 1
        ChildForm.Text = "Window " & m_ChildFormNumber

        ChildForm.Show()
    End Sub
    Private Sub CascadeToolStripMenuItem_Click(ByVal sender As Object, ByVal e As EventArgs) Handles CascadeToolStripMenuItem.Click
        Me.LayoutMdi(MdiLayout.Cascade)
    End Sub

    Private Sub TileVerticalToolStripMenuItem_Click(ByVal sender As Object, ByVal e As EventArgs) Handles TileVerticalToolStripMenuItem.Click
        Me.LayoutMdi(MdiLayout.TileVertical)
    End Sub

    Private Sub TileHorizontalToolStripMenuItem_Click(ByVal sender As Object, ByVal e As EventArgs) Handles TileHorizontalToolStripMenuItem.Click
        Me.LayoutMdi(MdiLayout.TileHorizontal)
    End Sub

    Private Sub ArrangeIconsToolStripMenuItem_Click(ByVal sender As Object, ByVal e As EventArgs) Handles ArrangeIconsToolStripMenuItem.Click
        Me.LayoutMdi(MdiLayout.ArrangeIcons)
    End Sub

    Private Sub CloseAllToolStripMenuItem_Click(ByVal sender As Object, ByVal e As EventArgs) Handles CloseAllToolStripMenuItem.Click
        ' Close all child forms of the parent.
        For Each ChildForm As Form In Me.MdiChildren
            ChildForm.Close()
        Next
    End Sub

    Private m_ChildFormNumber As Integer

    Private Sub PrestamoDeLibrosToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles PrestamoDeLibrosToolStripMenuItem.Click
        frmPrestamo.txtIDUsuario.text = txtIDUsuario.Text
        frmPrestamo.MdiParent = Me
        frmPrestamo.Show()
    End Sub

    Private Sub EjemplaresToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles EjemplaresToolStripMenuItem.Click
        frmEjemplar.txtIDUsuario.text = txtIDUsuario.Text
        frmEjemplar.MdiParent = Me
        frmEjemplar.Show()
    End Sub

    Private Sub TitulosToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles TitulosToolStripMenuItem.Click
        frmTitulo.txtIDUsuario.Text = txtIDUsuario.Text
        frmTitulo.MdiParent = Me
        frmTitulo.Show()
    End Sub

    Private Sub AutoresToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles AutoresToolStripMenuItem.Click
        frmAutor.txtIDUsuario.text = txtIDUsuario.Text
        frmAutor.MdiParent = Me
        frmAutor.Show()
    End Sub

    Private Sub JuzgadosToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles JuzgadosToolStripMenuItem.Click
        frmJuzgado.txtIDUsuario.Text = txtIDUsuario.Text
        frmJuzgado.MdiParent = Me
        frmJuzgado.Show()
    End Sub

    Private Sub ConsultasToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles ConsultasToolStripMenuItem.Click
        frmConsulta.txtIDUsuario.Text = txtIDUsuario.Text
        frmConsulta.MdiParent = Me
        frmConsulta.Show()
    End Sub

    Private Sub DocumentosDeReferenciaToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles DocumentosDeReferenciaToolStripMenuItem.Click
        frmProceso.txtIDUsuario.Text = txtIDUsuario.Text
        frmProceso.lblAbiertoDesde.Text = "1"
        frmProceso.MdiParent = Me
        frmProceso.Show()
    End Sub
    Private Sub PendientesToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles PendientesToolStripMenuItem.Click
        frmPendientes.txtIDUsuario.Text = txtIDUsuario.Text
        frmPendientes.MdiParent = Me
        frmPendientes.Show()

    End Sub

    Private Sub ExpedientesToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles ExpedientesToolStripMenuItem.Click
        frmExpedienteJuridico.txtIDUsuario.Text = txtIDUsuario.Text
        frmExpedienteJuridico.MdiParent = Me
        frmExpedienteJuridico.Show()
    End Sub

    Private Sub NajibahToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles NajibahToolStripMenuItem.Click
        Try
            Process.Start("http://www.najibah.mx/")
        Catch ex As Exception
            MsgBox(ex.Message)
        End Try
    End Sub

    Private Sub frmPrincipal_Load(sender As Object, e As EventArgs) Handles MyBase.Load
        'CargarPerfil()
    End Sub
    Private Sub CargarPerfil()
        Dim funcion As New FConsultasSql
        'Cargar para ver expedientes 1 todos,2responzable,3autorizado'
        If funcion.ActivarOpcion(txtIDUsuario.Text, 1) Or funcion.ActivarOpcion(txtIDUsuario.Text, 2) Or funcion.ActivarOpcion(txtIDUsuario.Text, 3) Or funcion.ActivarOpcion(txtIDUsuario.Text, 101) Then
        Else
            ExpedientesToolStripMenuItem.Enabled = False
        End If
        'carga para ver contactos'
        If funcion.ActivarOpcion(txtIDUsuario.Text, 40) Then
            AgendaDeContactosToolStripMenuItem.Enabled = True
        Else
            AgendaDeContactosToolStripMenuItem.Enabled = False
        End If
        'carga para ver consultas'
        If funcion.ActivarOpcion(txtIDUsuario.Text, 45) Or funcion.ActivarOpcion(txtIDUsuario.Text, 46) Then
            ConsultasToolStripMenuItem.Enabled = True
        Else
            ConsultasToolStripMenuItem.Enabled = False
        End If
        'cargar para ver Prestamos de libros
        If funcion.ActivarOpcion(txtIDUsuario.Text, 54) Then
            PrestamoDeLibrosToolStripMenuItem.Enabled = True
        Else
            PrestamoDeLibrosToolStripMenuItem.Enabled = False
        End If
        'cargar para ver Ejemplares
        If funcion.ActivarOpcion(txtIDUsuario.Text, 61) Then
            EjemplaresToolStripMenuItem.Enabled = True
        Else
            EjemplaresToolStripMenuItem.Enabled = False
        End If
        'cargar para ver titulos
        If funcion.ActivarOpcion(txtIDUsuario.Text, 65) Then
            TitulosToolStripMenuItem.Enabled = True
        Else
            TitulosToolStripMenuItem.Enabled = False
        End If
        'cargar para ver Autores
        If funcion.ActivarOpcion(txtIDUsuario.Text, 69) Then
            AutoresToolStripMenuItem.Enabled = True
        Else
            AutoresToolStripMenuItem.Enabled = False
        End If
        'cargar para ver Usuarios
        If funcion.ActivarOpcion(txtIDUsuario.Text, 94) Then
            UsuariosToolStripMenuItem.Enabled = True
        Else
            UsuariosToolStripMenuItem.Enabled = True
        End If
        'cargar para ver respaldos
        If funcion.ActivarOpcion(txtIDUsuario.Text, 92) Or funcion.ActivarOpcion(txtIDUsuario.Text, 93) Then
            RespaldosToolStripMenuItem.Enabled = True
        Else
            RespaldosToolStripMenuItem.Enabled = False
        End If
    End Sub

    Private Sub UsuariosToolStripMenuItem1_Click(sender As Object, e As EventArgs) Handles UsuariosToolStripMenuItem1.Click
        frmUsuarios.txtIDUsuario.Text = txtIDUsuario.Text
        frmUsuarios.MdiParent = Me
        frmUsuarios.Show()
    End Sub

    Private Sub AgendaDeContactosToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles AgendaDeContactosToolStripMenuItem.Click
        frmPersona.txtIDUsuario.Text = txtIDUsuario.Text
        frmPersona.MdiParent = Me
        frmPersona.Show()
    End Sub

    Private Sub RespaldosToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles RespaldosToolStripMenuItem.Click
        frmRespaldo.txtIDUsuario.Text = txtIDUsuario.Text
        frmRespaldo.MdiParent = Me
        frmRespaldo.Show()
    End Sub

    Private Sub SalirToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles SalirToolStripMenuItem.Click
        Me.Close()
        frmLogin.txtUsuario.Text = ""
        frmLogin.txtContraseña.Text = ""
        frmLogin.Show()
    End Sub
End Class
