CREATE FUNCTION [URH].[FN_AgentePublicoAudesp]()
RETURNS @AgentePublico TABLE 
(   
        nome VARCHAR(255) NOT NULL,
	cpf VARCHAR(20) NOT NULL,
	pis_pasep VARCHAR(20) NOT NULL, 
        dataNascimento VARCHAR(20) NOT NULL,     
        sexo SMALLINT NOT NULL, 
	descricaoSexo CHAR(1) NULL,
        nacionalidade SMALLINT NULL,
	descricaoNacionalidade VARCHAR(200) NULL,
	escolaridade SMALLINT NULL,
	descricaoEscolaridade VARCHAR(200) NULL,
	especialidade VARCHAR(255) NULL)

AS 

BEGIN

INSERT INTO @AgentePublico
	SELECT DISTINCT
		a.nome,
		a.cpf,
		a.numeroPISPASEP,
		a.dataNascimento,
		a.sexo,
		c.sexo,
		a.tipoNacionalidade,
		CASE c.codigoNacionalidade
			WHEN '' THEN 'Brasileiro Nato'
			ELSE tna.nacionalidade -- Estrangeiro/Naturalizado
		END AS descricaoNacionalidade,
		a.codigoEscolaridadeAudesp,
		a.escolaridade,
		a.especialidade
	FROM 
		[URH].[TB_AgentePublicoAudesp] a
	INNER JOIN
		CPS.TB_CargaProdespCadPes c
	ON c.cpf = a.cpf
	AND c.mesReferencia = a.mesReferencia
	AND c.anoReferencia = a.anoReferencia
	LEFT JOIN URH.TB_TipoNacionalidadeCPSAudespTCE t
		ON t.codigoCadPes = c.codigoNacionalidade
	LEFT JOIN URH.TB_TipoNacionalidadeAudesp tna
		ON tna.codigoTipoNacionalidade = t.codigoTipoNacionalidadeAudesp

RETURN

END
GO