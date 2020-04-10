The objective of this project is to be able to access a JDBC Database without the complexity of the JDBC API:

Example of use:

<pre>
                JdbcWrapper<Libro> testWrap = new JdbcWrapper<>();
		testWrap.setDataSource(ds);
		List<Libro> libros = testWrap.namedQuery(
				"select titulo, isbn, fecha, precio, texto from libros where ISBN = :isbn and titulo = :titulo", np -> {
					np.setInt("isbn", 1);
					np.setString("titulo", "El señor de los anillos");
				}, c -> {

					List<Libro> lista = new ArrayList<Libro>(100);
					while (c.next()) {
						Libro l = new Libro();
						l.setTitulo(c.getString(1));
						l.setISBN(c.getInt(2));
						l.setFecha(c.getDate(3));
						l.setPrecio(c.getBigDecimal(4));
						l.setTexto(c.getClobAsString(5));
						lista.add(l);
					}
					return lista;
				});
</pre>
