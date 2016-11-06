The MxResult class wraps return values from methods and contains information about whether the method achieved its intended result or not. This means method callers do not have to try-catch exceptions which might be thrown somewhere down the call stack, but can simply continue as planned if the MxResult.IsSuccess and either inspect the MxError contained in the Fail result to determine how best to handle it, or pass it up the chain to be handled at the top layer. This allows methods to be "honest" in their signatures, in that all possible outcomes from calling the method are contained in the MxResult return value. It allows exceptions to be caught at the lowest possible level and wrapped in a manageable container. 

## Usage

If a method 'public int FiftyFiftyCall()' may return exceptions, it can be called as follows:

    public MxResult DoSomethingDodgy()
    {
        //Do stuff

        try
        {
            var returnedInt = FiftyFiftyCall();
        }
        catch(Exception e)
        {
            return MxResult.Fail<int>(this, MxErrorCondition.Unspecified, e);
        }
        return MxResult.Ok<int>(returnedInt);
    }

Anything calling 'DoSomethingDodgy()' can do so as follows:

    var result = DoSomethingDodgy();
    if(result.IsSuccess)
    {
        var newInt = result.Value ++;
    {
    else
    {
        //Check ErrorCondition for specific cases if required,
        //Else pass it back up the chain
        return MxResult.Fail(this, result);
    }




