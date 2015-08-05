
1) Validated form
- Password repeat
compareAttribute: It would be the name of the attribute suffixed with _repeat.
compareValue : A constant value , it should be compared with input value.
operator : What type of condition we have to check They are ‘==’,’===’,’>’,’>=’,’<','<=', '!=','!==' Ex: Compare Password And Confirm Password:
***
`public function rules(){

    return [
        [[‘passwordConfirm’], ‘compare’, ‘compareAttribute’ => ‘password’],     

        // validates if the value of “password” attribute equals to that of “password_repeat”
        [‘password’, ‘compare’],//password_repeat

        [‘age’, ‘compare’, ‘compareValue’ => 18, ‘operator’ => ‘>=’],

        [[‘password’,’date_var’],’safe’],
    ];
}
`
***

- Checkbox validate