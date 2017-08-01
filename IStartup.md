Interface for defining startup logic that should be executed in the beginning of the game. The startup script should be placed on **the same** `GameObject` as the [[BlitEngine]] singleton and is executed after it has started.

## Definition

    public interface IStartup

## Methods

#### Init

    void Init()

Executed after the [[BlitEngine]] singleton script has started.