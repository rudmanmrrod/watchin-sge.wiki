## Editar y eliminar Clasificadores

*  **Endpoint:** api/utils/sorter-admin/<pk>
*  **Requiere Token:** Si
*  **Method:** GET, PUT, DELETE 
*  **Header:**
    **Content-Type:application/json**
    **Authorization: JWT <api-token>**
*  **Párametros:**

Estos valores son necesarios para editar un clasificador 
{
    "name_sorter": "",
    "group_sorter": null,
    "fk_sorter_id": ""
}