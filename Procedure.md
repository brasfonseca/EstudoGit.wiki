CREATE PROCEDURE [URH].[PROC_AtualizarAgentePublico]

AS

BEGIN

SET NOCOUNT ON;

BEGIN TRANSACTION

BEGIN TRY	

	DECLARE 		
		@dataReferencia CHAR(8)
	
	 SET @dataReferencia = '20161001' --Data de corte: 01/10/2016 - Início Movimentações AUDESP
	
	DECLARE @DadosCadPes TABLE
		(
			cpf VARCHAR(11)
		)
		INSERT INTO @DadosCadPes
		SELECT DISTINCT
			cadpes.cpf
		FROM CPS.TB_CargaProdespCadPes cadpes
		LEFT JOIN URH.TB_VinculoAfastamentoUsuario v
			ON v.codigoAfastamento = cadpes.codigoAfastamento
		LEFT JOIN URH.TB_VinculoAfastamentoSituacaoAudespTCE vAud
			ON vAud.codigoAfastamentoCPS = cadpes.codigoAfastamento
		WHERE cadpes.codigoAfastamento NOT IN ('U1', 'SP', 'S3', 'S2', 'L', 'J1', 'I1', 'H', '99', '97', '96', 
                                                       '91', '90', '88', '83', '75', '74', '73', '72', '71', '70', '64')
		AND cadpes.categNaoServidor = ''		
		AND dataInicioInterrupcao >= 
		CASE
			WHEN ISDATE(cadpes.dataInicioInterrupcao) > 0 THEN @dataReferencia
		END
		OR dataInicExercAdmissao >=
		CASE
			WHEN ISDATE(cadpes.dataInicExercAdmissao) > 0 THEN @dataReferencia
		END 
		OR dataAlterCargo >=
		CASE
			WHEN ISDATE(cadpes.dataAlterCargo) > 0 THEN @dataReferencia
		END 
		OR dataAlterCargo2Lot >=
		CASE
			WHEN ISDATE(cadpes.dataAlterCargo2Lot) > 0 THEN @dataReferencia
		END		

	DECLARE 
			@qtd INT,
			@contador INT,
			@cpf VARCHAR(11)

		SET @contador = 0
		SELECT
			@qtd = COUNT(cpf)
		FROM @DadosCadPes

		WHILE @contador < @qtd 
		BEGIN			
			
			SELECT TOP 1			
				@cpf = cpf
			FROM @DadosCadPes
			
			BEGIN

				IF NOT EXISTS (SELECT
								cpf
								FROM [URH].[TB_AgentePublicoAudesp]
								WHERE cpf = @cpf)								
				BEGIN					
					
					INSERT INTO [URH].[TB_AgentePublicoAudesp]
					   SELECT DISTINCT
							cadpes.mesReferencia,
							cadpes.anoReferencia,
							cadpes.nomeCompleto,		
							REPLICATE('0', 11 - LEN(cadpes.cpf)) + RTrim(cadpes.cpf),
							REPLICATE('0', 11 - LEN(cadpes.numeroPISPASEP)) + 
                                                        RTrim(cadpes.numeroPISPASEP),
							cadpes.dataNascimento,
							CASE cadpes.sexo
								WHEN 'M' THEN 1
								ELSE 2
							END AS sexo,		
							CASE cadpes.codigoNacionalidade
								WHEN '' THEN 1 --  -- Brasileiro Nato 
								ELSE t.codigoTipoNacionalidadeAudesp -- 
                                                                Estrangeiro/Naturalizado  
							END AS tipoNacionalidade,		
							et.codigoEscolaridadeAudesp,
							ea.escolaridade,
							es.especialidade
						FROM CPS.TB_CargaProdespCadPes cadpes																		
						LEFT JOIN URH.TB_TipoNacionalidadeCPSAudespTCE t
							ON t.codigoCadPes = cadpes.codigoNacionalidade
						LEFT JOIN URH.TB_EscolaridadeCPSAudespTCE et
							ON et.codigoEscolaridadeCPS = cadpes.codNivelEscolaridade COLLATE 
                                                        DATABASE_DEFAULT
						LEFT JOIN URH.TB_EscolaridadeAudesp ea
							ON ea.codigoEscolaridade = et.codigoEscolaridadeAudesp
						LEFT JOIN URH.TB_Especialidade es
							ON es.codigoEspecialidade = cadpes.tipoFormacaoUniv1 COLLATE 
                                                        DATABASE_DEFAULT						
						WHERE cpf = @cpf

					END
			END

			DELETE @DadosCadPes
			WHERE cpf = @cpf
		
			SET @contador = @contador + 1

		END

END TRY 
	BEGIN CATCH

		DECLARE @ErrorMessage NVARCHAR(4000);
		DECLARE @ErrorSeverity INT;
		DECLARE @ErrorState INT;

		SELECT
			@ErrorMessage = ERROR_MESSAGE(),
			@ErrorSeverity = ERROR_SEVERITY(),
			@ErrorState = ERROR_STATE();

		RAISERROR (@ErrorMessage, -- Message text.
		@ErrorSeverity, -- Severity.
		@ErrorState -- State.
		);

		ROLLBACK TRANSACTION

	END CATCH
	COMMIT TRANSACTION
END
GO