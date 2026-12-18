## ADDED Requirements

### Requirement: Perfil público verificable
El inicio SHALL identificar al autor mediante nombre público, descripción y áreas de interés aprobadas por él, además de ofrecer acceso a proyectos, escritura y contacto.

#### Scenario: Perfil aprobado
- **WHEN** se carga el inicio con datos de perfil aprobados
- **THEN** se muestran dichos datos y enlaces a las secciones sin afirmaciones no confirmadas.

#### Scenario: Dato opcional ausente
- **WHEN** el perfil no dispone de un CV o recurso opcional autorizado
- **THEN** no se presenta un enlace vacío, falso ni una credencial inventada.

### Requirement: Canales de contacto
La página de contacto SHALL ofrecer únicamente medios autorizados de comunicación y no requerir recopilación de información del visitante.

#### Scenario: Contacto disponible
- **WHEN** el visitante abre /contact/
- **THEN** puede identificar los medios habilitados y seguir sus enlaces reales sin registrarse.
