library(DiagrammeR)
DiagrammeR("graph TB;
Chancellor-->Governing_Council;
Governing_Council-->President;
President---University_Committees;

President-->VP:Institutional_Research,_Innovation_&_Dev't_IRID;
VP:Institutional_Research,_Innovation_&_Dev't_IRID---EXECUTIVE_ASSISTANT:VP_IRID;
VP:Institutional_Research,_Innovation_&_Dev't_IRID-->Director:Institutional_Advancement_&_Collaboration;
VP:Institutional_Research,_Innovation_&_Dev't_IRID-->Director:Information_Technology_Services;
Director:Information_Technology_Services-->HOD_Infrastr_&_Engineering;
HOD_Infrastr_&_Engineering-->Telecoms_&_Networks;
HOD_Infrastr_&_Engineering-->Systems_Engineering;
Director:Information_Technology_Services-->HOD_Enterprise_Computing;
HOD_Enterprise_Computing-->Academic_Computing;          
HOD_Enterprise_Computing-->Administrative_Computing;
Director:Information_Technology_Services-->HOD_Policy,_Strategy_&_Support;
HOD_Policy,_Strategy_&_Support-->End-User_Support_Services;
HOD_Policy,_Strategy_&_Support-->Planning,_Policy_&_Strategy;
VP:Institutional_Research,_Innovation_&_Dev't_IRID-->Director:Institutional_Research_&_Quality_Assurance;
VP:Institutional_Research,_Innovation_&_Dev't_IRID-->Director:Institutional_Planning_&_Dev't;

President-->The_University_Chaplain_MIST_Chaplaincy;
The_University_Chaplain:_MIST_Chaplaincy-->EXECUTIVE_ASSISTANT:TUC-MIST-CHAPLAINCY;
The_University_Chaplain:_MIST_Chaplaincy-->Assist._Chaplain_Faith_&_Worship;
The_University_Chaplain:_MIST_Chaplaincy-->Assist._Chaplain_Mission_&_Community_Services;
The_University_Chaplain:_MIST_Chaplaincy-->Assist._Chaplain_Wellbeing_&_Mindfulness;
The_University_Chaplain:_MIST_Chaplaincy-->Assist._Chaplain_Guidance_&_Counselling;

President-->Chief_Financial_&_Accounting_Officer_CFAO;
President-->Chief_Administrative_Officer:_Registrar;
President-.--Librarian;
President---Internal_Auditor;

President-->VP:Academics_&_Students_Affairs_PROVOST;
President---External_Auditor
")
            
            
           
DiagrammeR("graph TB;
Chancellor-->Governing_Council;
Governing_Council-->President;
President---University_Committees;

President-->VP:Institutional_Research,_Innovation_&_Dev't_IRID;
VP:Institutional_Research,_Innovation_&_Dev't_IRID---EXECUTIVE_ASSISTANT:VP_IRID; 
  

