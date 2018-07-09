CREATE FUNCTION [URH].[FN_CargoAudespPorID](@id INT)
RETURNS @Cargo TABLE 
(   
        idCargosAudesp SMALLINT NOT NULL,
	codigoCargo SMALLINT NOT NULL,
	nomeCargo VARCHAR(255) NOT NULL,
	tipoCargo SMALLINT NULL,
	descricaoTipoCargo NVARCHAR(100) NULL,
	regimeJuridico SMALLINT NULL, 
	descricaoRegimeJuridico NVARCHAR(100) NULL,
        escolaridade SMALLINT NOT NULL,     
	descricaoEscolaridade NVARCHAR(255) NULL,
        exercicioAtividade SMALLINT NULL, 
	descricaoExercicioAtividade NVARCHAR(100) NULL,
	formaProvimento SMALLINT NULL,    
	descricaoFormaProvimento NVARCHAR(100) NULL, 
	totalHorasTrabalho INT NULL
)

AS 

BEGIN

INSERT INTO @Cargo	
	SELECT DISTINCT
		ca.idCargosAudesp,
		ca.codigoCargoCPS,
		c.cargo,
		ca.tipoCargo,
		tc.cargoFuncao,
		ca.regimeJuridico,
		tr.tipoRegimeJuridico,
		ca.escolaridade,
		ea.escolaridade,
		ca.exercicioAtividade,
		te.tipoExercicioAtividade,
		ca.formaProvimento,
		tf.tipoFormaProvimento,
		ca.totalHorasTrabalho
	FROM CPS.TB_Cargo c
	INNER JOIN URH.TB_CargosAudesp ca
		ON ca.codigoCargoCPS = c.codigoCargo
	INNER JOIN URH.TB_TipoCargoFuncaoAudesp tc
		ON tc.codigoCargoFuncao = ca.tipoCargo
	INNER JOIN URH.TB_TipoRegimeJuridicoAudesp tr
		ON tr.codigoTipoRegimeJuridico = ca.regimeJuridico
	INNER JOIN URH.TB_EscolaridadeAudesp ea
		ON ea.codigoEscolaridade = ca.escolaridade
	INNER JOIN URH.TB_TipoExercicioAtividadeAudesp te
		ON te.codigoTipoExercicioAtividade = ca.exercicioAtividade
	INNER JOIN URH.TB_TipoFormaProvimentoAudesp tf
		ON tf.codigoTipoFormaProvimento = ca.formaProvimento
	WHERE
		ca.idCargosAudesp = @id

RETURN

END

GO